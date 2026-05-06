# Architecture Overview

## System Purpose

Convert inbound procurement emails into Oracle Fusion Cloud requisition drafts using AI-assisted extraction, with HIPAA-compliant PHI handling and human-in-the-loop validation.

## Architecture Principles

### 1. PHI-First Design
- **All email content passes through mandatory PHI redaction before reaching non-HIPAA services**
- AWS Comprehend Medical (HIPAA-eligible) redacts PHI before Bedrock/Textract processing
- Redaction map stored encrypted for audit trail
- No bypass mechanism - if Comprehend Medical fails, processing stops

### 2. Event-Driven Decoupling
- Components communicate via EventBridge events and SQS queues
- Loose coupling enables independent scaling and deployment
- Correlation ID propagates through entire pipeline for traceability

### 3. Fail-Safe Defaults
- Unknown/ambiguous emails route to human review (no auto-proceed)
- Low confidence scores trigger manual validation
- All DLQs have CloudWatch alarms and runbooks

### 4. Observability-Native
- Every decision point logged with correlation ID
- X-Ray tracing across Lambda, Step Functions, and external APIs
- CloudWatch dashboards track accuracy, latency, cost per email

### 5. Cost-Optimized Serverless
- Lambda for sporadic event-driven workload
- S3 Intelligent-Tiering for unpredictable access patterns
- Right-sized RDS (Single-AZ + RDS Proxy) vs expensive Multi-AZ

## High-Level Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. EMAIL INGESTION                                               │
│    Email → AWS SES → S3 raw-emails/ → EventBridge               │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. THREAD DETECTION (RFC 822)                                    │
│    Lambda: thread-detector (256MB, 10s)                          │
│    Parse RFC 822 headers: Message-ID, In-Reply-To, References   │
│    Query PostgreSQL for existing thread (thread_root_id lookup) │
│    EventBridge Routing:                                          │
│      - is_reply = false → email-authenticity-validator (Step 3) │
│      - is_reply = true, intent = AMENDMENT → amendment-processor│
│      - is_reply = true, intent = APPROVAL → approval-processor  │
│      - is_reply = true, intent = CLARIFICATION → clarification-merger│
│    Bypass Stages 3-5 for reply emails (skip security/extraction)│
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. EMAIL AUTHENTICATION CHECK (NEW)                              │
│    Validate SPF/DKIM/DMARC (score: 0-100)                       │
│    ≥80 PASS | 50-79 WARN | <50 FAIL → QUARANTINE                │
│    Rate limit: 3 failures → 10h suspension, 10 → 24h block      │
│    Cache DNS records in PostgreSQL dns_cache table (1h TTL)     │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. MALWARE SCAN (NEW)                                            │
│    Scan attachments via ClamAV/GuardDuty                         │
│    DETECTED → QUARANTINE + suspend sender 24h + alert TechOps   │
│    PASS → Continue processing                                    │
│    Log results to PostgreSQL malware_scan_log table             │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. EMAIL STORAGE                                                 │
│    Store in S3 raw-emails/ bucket                                │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 6. PHI REDACTION (HIPAA-CRITICAL)                                │
│    Comprehend Medical DetectPHI → Replace spans with [PHI-*]    │
│    Store redaction map in PostgreSQL (encrypted)                 │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 7. AI EXTRACTION WITH CLASSIFICATION (Haiku: 12s, Sonnet: 27s)  │
│    Single Bedrock API call with prompt caching (2,500 tokens)   │
│    Returns: is_requisition boolean + structured extraction data │
│    Dynamic model selection based on email complexity            │
│    NON_REQUISITION → ARCHIVE                                     │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 8. VALIDATION                                                    │
│    JSON Schema + business rules validation                      │
│    Missing data → NEEDS_CLARIFICATION (send clarification email)│
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 9. BUSINESS VALIDATION                                           │
│    Supplier lookup, budget check, policy triggers                │
│    Supplier not found → NEEDS_CLARIFICATION (Slack #techops)     │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 10. CONFIDENCE ROUTING                                           │
│     <0.70 → REVIEWING (human required)                            │
│     0.70-0.90 → REVIEWING (human recommended)                    │
│     ≥0.90 → AUTO_PROCEED                                         │
└──────────┬──────────────────────┬───────────────────────────────┘
           │                      │
           ▼                      ▼
  ┌────────────────┐    ┌─────────────────────┐
  │ 11a. ORACLE    │    │ 11b. HUMAN REVIEW UI│
  │ DRAFT CREATION │    │ Amplify SPA + AppSync│
  │ API failure →  │    └──────────┬──────────┘
  │ RETRY_PENDING  │               │ (After approval)
  │ (exponential   │               │
  │ backoff, max 5)│               ▼
  └────────┬───────┘    ┌──────────────────────┐
           └────────────┤ 11c. ORACLE DRAFT    │
                        │ POST Draft Req       │
                        └──────────┬───────────┘
                                   │
                                   ▼
                        ┌──────────────────────┐
                        │ 12. ORACLE SUBMISSION│
                        │ POST /purchaseReqs   │
                        └──────────┬───────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ 13. RBAC APPROVAL WORKFLOW (NEW)                                 │
│     Assign to MANAGER (24h SLA)                                  │
│     Send reminders at 12h, 20h, 24h (email/Slack/in-app)        │
│     SLA breach → Escalate to DIRECTOR (48h SLA)                  │
│     Track in PostgreSQL approval_tracking table                  │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 14. STATUS MONITORING                                            │
│     Poll Oracle approval status via EventBridge cron (30 min)    │
│     APPROVED → Notify requester (email + Slack)                  │
│     REJECTED → Notify with reason, update status to REJECTED     │
│     Log all state transitions to status_change_log table         │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components

### Ingestion Layer
- **Amazon SES**: Email receiver (40 MB message size limit)
- **S3 Raw Bucket**: Immutable storage with Object Lock for compliance
- **RFC 822 Headers**: Message-ID, In-Reply-To, References for thread detection

### Security Layer
- **Email Authenticity Validator**: SPF/DKIM/DMARC verification with scoring system (SPF 40pts + DKIM 40pts + DMARC 20pts = 100pts). Routes based on score: ≥80 PASS, 50-79 WARN, <50 FAIL (quarantine). Uses PostgreSQL `dns_cache` table for cached lookups with 1-hour TTL.
- **Malware Scanner**: Hybrid approach with GuardDuty S3 Malware Protection (production) + ClamAV Lambda layer (dev/staging). Detects known malware signatures, suspicious file types, embedded macros, archive bombs. Results logged to PostgreSQL `malware_scan_log` table.
- **Rate Limiter**: Token bucket algorithm with PostgreSQL `rate_limit_tracking` table. Thresholds: 50 emails/hour per sender, 100 emails/hour per domain. 3 failures → 10-hour user suspension, 10 failures → 24-hour domain block.
- **Quarantine Manager**: Isolated S3 bucket with Object Lock Compliance mode for suspicious emails and malicious attachments. Lambda-only access with 7-year retention.

### HIPAA Compliance Layer
- **Comprehend Medical**: PHI detection and entity extraction
- **PHI Redaction Lambda**: Replace PHI spans with placeholders
- **RDS Redaction Log**: Encrypted audit trail of all redactions

### AI Processing Layer
- **Requisition Extractor** (Claude 3 Haiku/Sonnet): Combined classification + extraction in single call
  - Prompt caching: 2,500 tokens (system instructions, schema, examples) cached for 5 minutes
  - Cache hit rate: ~85% (based on 5-minute TTL and email arrival patterns)
  - Returns `is_requisition` boolean + structured extraction data
- **Reply Intent Classifier**: Classifies reply emails (AMENDMENT | APPROVAL | CLARIFICATION | NOISE)
- **Complexity Scorer**: Heuristics to route Haiku vs Sonnet
- **Amendment Processor**: Extracts changes from amendment emails and creates new requisition versions
- **Textract Processor**: OCR for PDF/image attachments

### Validation Layer
- **JSON Schema Validator**: Structural validation
- **Business Rules Engine**: Domain-specific constraints (currencies, cost centers)
- **Confidence Router**: Threshold-based decision tree

### Integration Layer
- **Oracle Client**: OAuth 2.0 client credentials flow
- **Token Manager**: In-memory cache + Secrets Manager refresh
- **Rate Limiter**: Lambda reserved concurrency + SQS throttling
- **Webhook Receiver**: Optional API Gateway for Oracle callbacks

### Human Review Layer
- **PostgreSQL Work Queue**: Review tasks in `human_review` table
- **Amplify Frontend**: React SPA with Cognito auth
- **AppSync GraphQL**: Real-time updates for reviewers via PostgreSQL subscriptions
- **Override Logger**: Capture human edits for feedback loop

### Observability Layer
- **CloudWatch Metrics**: Custom metrics (accuracy, latency, cost)
- **X-Ray Tracing**: End-to-end request tracing
- **CloudWatch Logs**: Structured JSON logging
- **SNS Alerting**: SEV1/SEV2/SEV3 topic hierarchy

### RBAC Notification Layer
- **SLA Monitor**: Tracks approval deadlines with configurable reminder intervals per role (MANAGER 24h → DIRECTOR 48h → VP 72h → CFO 96h). EventBridge cron runs hourly to query PostgreSQL `approval_tracking` table for pending approvals approaching SLA deadline.
- **Multi-Channel Notification Service**:
  - **Email**: SES with HTML templates including approval buttons, requisition summary, and SLA countdown
  - **Slack**: Bot OAuth with interactive buttons (Approve/Reject) via API Gateway webhook handlers
  - **In-App**: AppSync GraphQL API with WebSocket subscriptions for real-time notifications
- **Escalation Engine**: Automatic escalation on SLA breach with no response. Creates new `approval_tracking` record for escalated role, marks previous as ESCALATED, notifies both current and escalated approver. Terminal escalation to CFO generates SEV2 alert to ops team.
- **Data Storage**: All approval tracking data stored in PostgreSQL tables: `approval_tracking`, `approval_roles`, `reminder_schedules`

### Email Threading Layer (Cross-Cutting Concern)*
- **Thread Detection**: RFC 822 headers (Message-ID, In-Reply-To, References) - occurs early at Step 2
- **Reply Classification**: AI-based intent detection (AMENDMENT | APPROVAL | CLARIFICATION)
- **Amendment Handler**: Creates requisition versions with parent-child linkage
- **Fallback Matching**: Subject + sender + date proximity for missing headers
- **Approval Router**: Updates requisition status based on manager approval emails
- **Clarification Merger**: Combines multi-email context for complete extraction
- **Duplicate Prevention**: Detects existing threads to prevent duplicate requisitions

*Note: Thread detection occurs early (Step 2) but thread-aware processing spans AI Extraction (reply intent), Validation (amendment merging), and Integration (approval status updates). This is a cross-cutting architectural concern, not a sequential layer.

## Orchestration Pattern

### Step Functions State Machine (Standard Workflow)

**Why Standard vs Express:**
- Express Workflows: 5-minute max execution, no human wait states
- Standard Workflows: Unlimited duration, supports human approval tasks
- Human review can take hours/days → **Standard is required**

**State Machine Flow (22 orchestration states):**

**IMPORTANT DISTINCTION:** This state machine defines 22 orchestration states that control Step Functions execution flow. These are separate from the 25 business status values stored in PostgreSQL's `requisition.status` column (24 original + THREADED) (see [Data Models](../data-models.md) for the complete requisition_status enum). Some orchestration states (Pass, Choice) have no corresponding business status, while some business statuses represent outcomes of multiple orchestration states.

```
1. IngestMetadata (Pass state)
2. DetectThread (Lambda task) ← RFC 822 header parsing (In-Reply-To, References)
3. RouteReplies (Choice state) ← NEW: Routes reply emails to bypass security/extraction
   - If is_reply = false → ValidateEmailAuthenticity (continue normal flow)
   - If is_reply = true, intent = AMENDMENT → amendment-processor Lambda
   - If is_reply = true, intent = APPROVAL → approval-processor Lambda
   - If is_reply = true, intent = CLARIFICATION → clarification-merger Lambda
4. ValidateEmailAuthenticity (Lambda task) ← SPF/DKIM/DMARC scoring
5. ScanForMalware (Lambda task) ← ClamAV/GuardDuty
6. StoreEmail (Lambda task) ← S3 raw-emails/
7. RedactPHI (Lambda task) ← HIPAA control point
8. ExtractDataWithClassification (Lambda task - Bedrock Haiku/Sonnet with prompt caching)
9. RouteBasedOnClassification (Choice on `is_requisition` field)
   - If is_requisition = false → ArchiveEmail (Lambda) → End
   - If is_requisition = true → Continue
10. ValidateSchema (Lambda task)
11. ValidateBusiness (Lambda task) ← Supplier lookup, budget check
12. ComputeConfidence (Pass state with intrinsic functions)
13. ChoiceRouting:
    - If confidence ≥ 0.90 → CreateOracleDraft
    - Else → QueueHumanReview → WaitForApproval → CreateOracleDraft
14. CreateOracleDraft (Lambda task with retry) ← Exponential backoff on failure
15. SubmitToOracle (Lambda task) ← POST /purchaseRequisitions
16. AssignApprovalRole (Lambda task) ← RBAC role mapping
17. TrackApproval (Lambda task) ← Create approval_tracking record
18. MonitorSLA (Lambda task) ← Check SLA deadline
19. SendNotifications (Lambda task) ← Email/Slack/in-app
20. CheckEscalation (Lambda task) ← Auto-escalate on SLA breach
21. MonitorOracleStatus (Lambda task) ← Poll approval status
22. Success (end state)

Error Handling:
- Catch blocks for each Lambda task → HandleFailure state
- HandleFailure → DLQ publish → SNS alert → End
```

### State Machine vs Business Status Distinction

The system tracks requisition progress using two parallel but distinct state models:

**1. Step Functions Orchestration States (22 total):**
Control flow states in the state machine that manage execution logic. These include:
- **Task States**: Lambda function invocations (DetectThread, RedactPHI, ExtractDataWithClassification, etc.)
- **Choice States**: Decision points based on conditions (RouteReplies, RouteBasedOnClassification, ChoiceRouting)
- **Pass States**: Data transformation without Lambda invocation (IngestMetadata, ComputeConfidence)
- **End States**: Terminal workflow states (Success)

**2. Business Status Values (24 total in PostgreSQL enum):**
User-facing status values stored in the `requisition.status` column representing the business state of a requisition. See [Data Models](../data-models.md) for the complete `requisition_status` enum definition.

**Key Differences:**
- Orchestration states represent execution flow; business statuses represent requisition lifecycle
- Some orchestration states (Pass, Choice) have no corresponding business status
- Some business statuses represent the outcome of multiple orchestration states
- Business statuses are queryable via SQL and exposed to end users in the review UI
- Orchestration states are internal to Step Functions and not directly user-visible

**Example Mapping:**
- RouteReplies (Choice state) → No business status update
- ValidateEmailAuthenticity + ScanForMalware → SCANNING business status
- ExtractDataWithClassification → EXTRACTING or CLASSIFYING business status
- CreateOracleDraft → DRAFTING or DRAFT_FAILED business status

For the complete state mapping table, see [Workflow Reference](../../WORKFLOW_REFERENCE.md).

**Lambda Functions (27 request-processing + 2 scheduled = 29 total):**

See [WORKFLOW_REFERENCE.md Lambda Function Catalog](../WORKFLOW_REFERENCE.md#lambda-function-catalog) for the canonical list with memory/timeout configurations.

**Core Processing (8):** email-ingestion-handler, phi-redaction-handler, ai-extraction-processor, attachment-text-extractor, attachment-processor, clarification-email-sender, clarification-merger, email-archiver

**Security (5):** email-authenticity-validator, malware-scanner, rate-limiter, virus-definition-updater, dns-cache-warmer

**Orchestration & Threading (6):** thread-detector, amendment-processor, approval-processor, approval-router, review-assignment-handler (includes queue management), state-transition-validator

**RBAC & Notification (3):** rbac-notification-service, sla-monitor, slack-integration-handler

**Data Validation (3):** schema-validator, oracle-budget-checker, vendor-sanctions-screener

**Oracle Integration (2):** oracle-draft-creator, oracle-status-poller

**Scheduled (2, not part of request pipeline):** audit-trail-generator (monthly cron), database-archive-cleanup (quarterly cron)

## Service Selection Rationale

| Requirement | Service Choice | Alternative Considered | Decision Rationale |
|-------------|---------------|------------------------|-------------------|
| Email ingestion | SES | Microsoft Exchange on-prem | SES: serverless, $0.10 per 1000 emails, EventBridge integration |
| PHI detection | Comprehend Medical | Custom NER model | Comprehend Medical: HIPAA BAA-eligible, pre-trained for medical entities |
| AI extraction | Bedrock Claude | OpenAI GPT-4, AWS HealthLake | Bedrock: HIPAA mitigation via redaction, AWS-native, no PII leaves AWS |
| OCR | Textract | Google Vision API, Tesseract | Textract: AWS-native, async API for large PDFs, table extraction |
| Orchestration | Step Functions Standard | Lambda direct invocation | Step Functions: visual workflow, built-in retry/error handling |
| Database | RDS PostgreSQL (all data including hot-path caching) | Separate cache layer (Redis, Memcached) | PostgreSQL-only: relational, ACID, SQL queries, unified backup/monitoring, simpler operations. RDS Proxy provides sub-10ms query performance for DNS cache and rate limit lookups. Single data store simplifies operations. |
| Human review UI | Amplify + AppSync | Custom EC2 web app | Amplify: serverless, auto-scaling, integrated auth with Cognito |
| Observability | CloudWatch + X-Ray | Datadog, New Relic | CloudWatch: AWS-native, no egress costs, integrated with all services |

## Non-Functional Requirements

### Reliability
- **Availability SLA**: 99.9% monthly (43 minutes downtime/month allowed)
- **Multi-AZ**: RDS PostgreSQL across 2 AZs
- **No Single Points of Failure**: Lambda scales automatically, NAT Gateway per AZ

### Scalability
- **Baseline**: 200 emails/day (~8 emails/hour)
- **Peak**: 1000 emails/day (~40 emails/hour burst)
- **Scaling Strategy**:
  - Lambda: Auto-scales to 1000 concurrent executions (account default)
  - SQS: Unlimited queue depth
  - RDS: Provisioned IOPS for 100 connections (sufficient for Lambda burst)
  - Bedrock: Request quota increase to 500 req/min Haiku, 200 req/min Sonnet

### Performance
- **End-to-end latency (auto-proceed path)**: <4 minutes p95 (improved via prompt caching)
  - PHI redaction: <10s
  - AI Extraction with Classification (Haiku): <12s, (Sonnet): <27s (includes prompt caching)
  - Validation: <5s
  - Oracle API: <10s
  - Overhead (Step Functions, SQS): <60s
- **Prompt cache hit rate**: >80% (5-minute TTL)
- **Human review path**: <24 hours (depends on reviewer availability)

### Cost
- **Target**: <$1.20 per email at 200 emails/day scale
- **Actual estimate**: ~$0.14 per email ($841.15/month for 200 emails/day at 6,000 emails/month baseline)
- **Cost breakdown** (see [Cost Model](../operations/cost-model.md) for detailed breakdowns):
  - AI/ML Services: $140 (17%)
  - Data Storage (RDS + S3): $135 (16%)
  - S3 API Requests: $129.60 (15%)
  - AWS Support: $100 (12%)
  - Security Layer: $90 (11%)
  - Networking (NAT + VPC Endpoints): $78 (9%)
  - Compute (Lambda + Step Functions): $47.75 (6%)
  - RBAC Notifications: $40 (5%)
  - VPC Flow Logs (HIPAA): $37 (4%)
  - Observability: $35 (4%)
  - Security (KMS + Secrets): $4.80 (1%)
  - Messaging: $4 (< 1%)
  - **Total:** $841.15/month (percentages rounded to nearest whole number, sum to 100%)
- **Cost correction note**: Updated 2026-03-16 to include previously omitted S3 API requests ($129.60/month) and VPC Flow Logs ($37/month for HIPAA compliance)
- **PostgreSQL-only architecture**: All structured data including hot-path caching (DNS records, rate limits) is stored in PostgreSQL with RDS Proxy for sub-10ms query performance. Single data store simplifies operations with unified backup, monitoring, and SQL queries.
- **Cost optimization levers**:
  - Use Haiku (80% of emails) vs Sonnet (20%)
  - S3 Intelligent-Tiering for unpredictable access patterns
  - Single-AZ RDS with RDS Proxy for connection pooling
  - Reserved concurrency limits (prevent runaway Bedrock costs)
  - PostgreSQL table-level caching for DNS records and rate limits (reduces external API calls)

## Security Layers

### 1. Network Security
- VPC with private subnets (no public IPs for Lambda/RDS)
- Security groups: least privilege (only required ports)
- NACLs: subnet-level deny rules
- VPC endpoints: data stays in AWS backbone (no internet egress for S3, Secrets Manager)

### 2. Encryption
- **At rest**: KMS CMK for S3, RDS, Secrets Manager, SQS, SNS
- **In transit**: TLS 1.2+ for all external APIs (Oracle, Graph)
- **Application-level**: Redaction map encrypted in PostgreSQL

### 3. IAM
- Per-Lambda execution roles with scoped resource ARNs (no wildcards)
- Permission boundaries on CI/CD roles
- No IAM users (only roles with AssumeRole)

### 4. Audit
- Every Lambda invocation logged to CloudWatch Logs (1-year retention)
- Long-term audit logs (7 years) in S3 with Object Lock Compliance mode
- X-Ray trace IDs linked to audit records

## Disaster Recovery

- **RPO (Recovery Point Objective)**: <1 hour
- **RTO (Recovery Time Objective)**: <4 hours

**Backup Strategy:**
- RDS automated backups: Daily snapshots, 35-day retention
- S3 versioning enabled on critical buckets
- Cross-region replication for `audit-logs/` prefix to us-west-2

**Recovery Procedure:**
1. Deploy CDK stacks to DR region (us-west-2)
2. Restore RDS from latest snapshot (~30 minutes)
3. Update DNS/SES rules to point to DR region
4. Validate end-to-end workflow with test email
5. Monitor CloudWatch dashboards for anomalies

---

**Next Steps:**
- See [AWS Infrastructure](./aws-infrastructure.md) for detailed VPC design
- See [Event Flows](./event-flows.md) for EventBridge schema details
- See [HIPAA Compliance](../security/hipaa-compliance.md) for PHI controls
