# AI-Requisition Documentation Index

## System Overview

The AI-Assisted Oracle Requisition Automation system is a HIPAA-compliant, serverless AWS architecture that converts procurement emails into Oracle Fusion Cloud requisition drafts using AI extraction, human-in-the-loop validation, and automated approval workflows.

### Key Metrics

- **27 Lambda functions** across 7 functional categories (+ 2 scheduled cron functions = 29 total)
- **22 Step Functions orchestration states** (execution control flow)
- **25 business status values** (PostgreSQL enum for requisition lifecycle, including THREADED)
- **Monthly cost:** $841.15 ($0.14 per email at 6,000 emails/month)
- **Architecture:** HIPAA-compliant serverless with event-driven processing
- **Database:** PostgreSQL RDS for all structured data (unified data store)
- **Processing time:** <4 minutes p95 for auto-proceed path

---

## 1. Overview & Quick Start

### [README.md](./README.md)
**Purpose:** Project overview, system capabilities, and implementation roadmap

**Key Topics:**
- System performance targets and capabilities
- Critical pre-implementation requirements (BLOCKING items)
- 6-phase implementation roadmap
- Technology stack and architecture summary
- Cost estimates and ROI analysis

**When to read:** Start here for project overview and implementation planning

---

### [docs/WORKFLOW_REFERENCE.md](./docs/WORKFLOW_REFERENCE.md)
**Purpose:** End-to-end workflow walkthrough with state models and service mapping

**Key Topics:**
- 10-stage processing workflow from email receipt to Oracle completion
- Complete state model: 22 orchestration states vs 25 business status values (24 + THREADED)
- State mapping table (Step Functions states → PostgreSQL business statuses)
- AWS services by stage with service selection rationale
- Key workflow characteristics (event-driven, security, intelligent routing)

**When to read:** Essential for understanding system flow and state management

---

## 2. Architecture Documentation

### [docs/architecture/overview.md](./docs/architecture/overview.md)
**Purpose:** High-level system design, architecture principles, and component interaction

**Key Topics:**
- 5 core architecture principles (PHI-First, Event-Driven, Fail-Safe, Observable, Cost-Optimized)
- Detailed data flow diagram with 14 processing stages
- Core components by layer (Ingestion, Security, HIPAA, AI, Validation, Integration, Review, RBAC)
- Orchestration pattern: Step Functions Standard Workflow (22 states)
- Service selection rationale vs alternatives
- Non-functional requirements (99.9% availability, <4 min p95 latency)
- Security layers and disaster recovery strategy

**When to read:** Essential for understanding system design and architecture decisions

---

### [docs/architecture/aws-infrastructure.md](./docs/architecture/aws-infrastructure.md)
**Purpose:** AWS service configurations, VPC topology, and infrastructure setup

**Key Topics:**
- VPC design with private subnets and NAT Gateways
- Security groups and NACLs configuration
- RDS PostgreSQL setup (Single-AZ + RDS Proxy)
- S3 bucket structure and lifecycle policies
- Lambda function configurations and memory allocations
- EventBridge event routing patterns

**When to read:** Required for infrastructure deployment and AWS service provisioning

---

### [docs/architecture/event-flows.md](./docs/architecture/event-flows.md)
**Purpose:** EventBridge event schemas, routing rules, and inter-service communication

**Key Topics:**
- Event schema definitions for all processing stages
- EventBridge routing rules and pattern matching
- SQS queue configurations (visibility timeout, DLQ settings)
- Event correlation ID propagation for tracing
- Error handling and retry patterns

**When to read:** Required for understanding event-driven architecture and debugging

---

## 3. Component Documentation

### [docs/components/email-ingestion.md](./docs/components/email-ingestion.md)
**Purpose:** Email reception, storage, and initial processing

**Key Topics:**
- Amazon SES configuration and receipt rules
- S3 storage structure for raw emails
- Email metadata extraction and parsing
- RFC 822 header extraction (Message-ID, In-Reply-To, References)
- Initial EventBridge event publication

---

### [docs/components/email-threading.md](./docs/components/email-threading.md)
**Purpose:** Email thread detection, reply handling, and intelligent routing

**Key Topics:**
- RFC 822 thread detection using Message-ID, In-Reply-To, References headers
- Reply intent classification (AMENDMENT | APPROVAL | CLARIFICATION | NOISE)
- Intelligent routing: bypass security/extraction for reply emails
- Amendment processor with requisition versioning
- Approval processor for manager approval emails
- Fallback matching for emails with missing headers
- Duplicate requisition prevention

**When to read:** Critical for understanding amendment workflows and approval handling

---

### [docs/components/phi-redaction.md](./docs/components/phi-redaction.md)
**Purpose:** PHI detection and redaction for HIPAA compliance

**Key Topics:**
- AWS Comprehend Medical integration for PHI detection
- PHI entity types and confidence scoring
- Redaction map storage in encrypted PostgreSQL table
- Attachment processing for PDF/image PHI redaction
- PHI-first design principle implementation

**When to read:** CRITICAL for HIPAA compliance understanding

---

### [docs/components/ai-extraction.md](./docs/components/ai-extraction.md)
**Purpose:** AI-powered classification and data extraction using Claude 3 models

**Key Topics:**
- Combined classification + extraction in single Bedrock API call
- Model selection: Haiku (simple) vs Sonnet (complex) routing
- Prompt caching strategy (2,500 tokens, 5-minute TTL, ~85% hit rate)
- Complexity scoring heuristics for model routing
- Cost comparison (80/20 Haiku/Sonnet = $1.14 per 1000 emails)
- Prompt engineering templates with system instructions
- Few-shot examples for simple and complex requisitions
- Confidence scoring and threshold routing
- Multi-model fallback chain

**When to read:** Essential for AI extraction configuration and prompt engineering

---

### [docs/components/data-validation.md](./docs/components/data-validation.md)
**Purpose:** Schema validation, business rules, and confidence routing

**Key Topics:**
- JSON schema validation against Oracle Fusion schema
- Business rule validation (cost center, budget availability, approval thresholds)
- Confidence threshold routing (<0.70, 0.70-0.90, ≥0.90)
- Data enrichment with default values and lookup codes
- Clarification email generation for missing data

---

### [docs/components/human-review.md](./docs/components/human-review.md)
**Purpose:** Human review workflow for low-confidence extractions

**Key Topics:**
- Review assignment logic based on department/cost center
- AWS Amplify SPA with Cognito authentication
- AWS AppSync GraphQL API for real-time UI updates
- Review queue management in PostgreSQL
- Override tracking with before/after values and reason codes
- Feedback loop for AI model improvement

---

### [docs/components/approval-workflow.md](./docs/components/approval-workflow.md)
**Purpose:** Multi-channel RBAC approval notifications and SLA tracking

**Key Topics:**
- 4-tier approval hierarchy (MANAGER → DIRECTOR → VP → CFO)
- Multi-channel delivery (Email via SES, Slack with interactive buttons, In-app via AppSync)
- SLA tracking with automatic escalation (24h/48h/72h/96h thresholds)
- Notification deduplication and retry logic
- Interactive approval via Slack buttons
- PostgreSQL-based approval tracking and reminder scheduling

**When to read:** Required for understanding approval workflows and SLA management

---

### [docs/components/oracle-integration.md](./docs/components/oracle-integration.md)
**Purpose:** Oracle Fusion Cloud SaaS API integration

**Key Topics:**
- OAuth 2.0 client credentials flow implementation
- Token acquisition and proactive refresh (5 min before expiry)
- Oracle API endpoints (POST requisition, GET status)
- Field mapping from canonical model to Oracle payload
- Lookup tables for Oracle Person ID, BU ID (PostgreSQL cache, 7-day TTL)
- Rate limiting with Lambda reserved concurrency
- Exponential backoff for HTTP 429/5xx errors
- Error classification (transient vs non-transient)
- Idempotency handling for 409 Conflict responses
- Post-submission monitoring (polling + optional webhook)

**When to read:** Critical for Oracle API integration and error handling

---

### [docs/components/archival.md](./docs/components/archival.md)
**Purpose:** Requisition lifecycle completion and long-term archival

**Key Topics:**
- Status finalization (COMPLETED, FAILED, ARCHIVED)
- Audit trail export for compliance
- S3 Intelligent-Tiering for long-term storage
- 7-year retention for HIPAA compliance
- Notification to requestor with requisition number

---

## 4. Security & Compliance

### [docs/security/hipaa-compliance.md](./docs/security/hipaa-compliance.md)
**Purpose:** HIPAA controls, PHI handling requirements, and compliance verification

**CRITICAL DOCUMENT - Review First**

**Key Topics:**
- AWS HIPAA BAA status verification checklist
- PHI taxonomy (what qualifies as PHI in requisition emails)
- HIPAA-eligible services matrix (Bedrock/Textract NOT eligible)
- PHI redaction architecture using Comprehend Medical
- Security hardening layer ($100/month):
  - Email authentication (SPF/DKIM/DMARC validation)
  - Malware scanning (ClamAV + GuardDuty)
  - Rate limiting with token bucket algorithm
- Minimum necessary principle implementation
- Audit trail requirements (7-year retention)
- Encryption at rest/in transit specifications
- Row-level security policies for PHI data

**When to read:** BLOCKING - Must read before implementation

---

### [docs/security/iam-policies.md](./docs/security/iam-policies.md)
**Purpose:** IAM roles, policies, and permission boundaries

**Key Topics:**
- Per-Lambda execution roles with scoped resource ARNs
- KMS key policies for encryption
- Secrets Manager access policies for Oracle credentials
- S3 bucket policies with least privilege access
- Permission boundaries for CI/CD roles
- No IAM users policy (AssumeRole only)

---

## 5. Operations & Deployment

### [docs/operations/cost-model.md](./docs/operations/cost-model.md)
**Purpose:** Detailed cost breakdown, optimization strategies, and scaling analysis

**Key Topics:**
- **Baseline cost:** $841.15/month at 6,000 emails/month ($0.14/email)
- Cost breakdown by category:
  - S3 API Requests: $129.60 (16%)
  - Data Storage (RDS + S3): $135 (17%)
  - AI/ML Services: $140 (17%)
  - Networking (NAT + VPC + Flow Logs): $115.50 (14%)
  - AWS Support: $100 (12%)
  - Security Layer: $90 (11%)
  - Compute (Lambda + Step Functions): $57.30 (7%)
- Cost scaling analysis at 500, 1000 emails/day
- Optimizations already applied (saves $400-700/month):
  - PostgreSQL-only architecture (unified data store)
  - Single-AZ RDS + RDS Proxy vs Multi-AZ
  - S3 Intelligent-Tiering
  - Haiku-first routing (80/20 split)
  - Reserved Lambda concurrency limits
- Additional optimization strategies (optional)
- Cost monitoring setup (Budget Alarms, Cost Anomaly Detection)
- ROI analysis ($59,190/month net savings)

**When to read:** Essential for cost planning and optimization

---

### [docs/operations/observability-dashboard.md](./docs/operations/observability-dashboard.md)
**Purpose:** CloudWatch dashboards, alarms, metrics, and PagerDuty integration

**Key Topics:**
- 10 CloudWatch dashboard widgets:
  - RequisitionsByStatus (line chart)
  - OracleAPISuccessRate (gauge)
  - MalwareDetectionRate (number)
  - ExtractionConfidenceDistribution (histogram)
  - HumanReviewQueueDepth (number)
  - EmailProcessingLatency (p50/p95/p99)
  - CostPerEmail (number)
  - PHIRedactionRate (percentage)
  - ApprovalSLACompliance (percentage)
  - LambdaErrorRate (line chart)
- 15 CloudWatch alarms (3-tier severity):
  - SEV1 (PagerDuty): Oracle API failure rate >10%, PHI redaction failures
  - SEV2 (Email + Slack): DLQ depth >50, human review queue >100
  - SEV3 (Slack): Extraction confidence <0.70 rate >30%, cost spike
- 7 custom CloudWatch metrics
- 3 operational runbooks (DLQ investigation, Oracle failure, AI degradation)
- Cost: $35/month

**When to read:** Required for operational monitoring and alerting setup

---

### [docs/operations/implementation-phases.md](./docs/operations/implementation-phases.md)
**Purpose:** 5-phase implementation roadmap over 12 weeks

**Key Topics:**
- Phase 1: Security Hardening (Weeks 1-3)
  - Email authentication, malware scanning, rate limiting
- Phase 2: RBAC Notifications (Weeks 4-6)
  - Multi-channel approvals, SLA tracking, escalation
- Phase 3: Enhanced Status Model (Weeks 7-8)
  - 25 business status values (24 + THREADED), state transition validation
- Phase 4: Observability Dashboard (Week 9)
  - CloudWatch widgets, alarms, PagerDuty integration
- Phase 5: Production Hardening (Weeks 10-12)
  - Load testing, runbooks, compliance verification
- Deliverables, success criteria, and testing strategy per phase

**When to read:** Essential for implementation planning and execution

---

### [docs/deployment.md](./docs/deployment.md)
**Purpose:** CI/CD pipeline, CDK deployment, and infrastructure as code

**Key Topics:**
- CDK stack structure (9 stacks):
  - Network, Security, Data, Ingestion, PHI Redaction, AI Extraction, Oracle, Human Review, Observability
- Deployment prerequisites and AWS service quotas
- CDK deployment commands and stack dependencies
- Environment-specific configurations (dev, staging, prod)
- Blue/green deployment strategy
- Rollback procedures

---

## 6. Data Models & API Reference

### [docs/data-models.md](./docs/data-models.md)
**Purpose:** PostgreSQL schema, S3 structure, and data retention policies

**Key Topics:**
- **PostgreSQL-only architecture decision:** Single database for all structured data
- 7 core PostgreSQL tables with DDL:
  - `email_message` (email metadata with RFC 822 headers)
  - `requisition` (extracted requisition data with 24 status values)
  - `requisition_line_item` (line items)
  - `phi_redaction_log` (HIPAA audit trail)
  - `extraction_result` (AI output for feedback loop)
  - `human_review` (review tasks and overrides)
  - `audit_log` (universal audit trail)
- Additional tables for security and RBAC:
  - `dns_cache` (SPF/DKIM/DMARC caching, 1-hour TTL)
  - `rate_limit_tracking` (token bucket per sender)
  - `malware_scan_log` (ClamAV/GuardDuty results)
  - `approval_tracking` (SLA monitoring and escalation)
  - `approval_roles` (RBAC hierarchy)
  - `status_change_log` (state transition audit)
- S3 bucket structure (raw-emails/, attachments/, processed/, audit-logs/)
- S3 lifecycle policies (Glacier transitions, 7-year retention)
- RDS backup strategy (35-day retention, point-in-time recovery)
- Data retention policy table

**When to read:** Required for database schema understanding and data modeling

---

## 7. Testing & Quality

### [docs/testing/strategy.md](./docs/testing/strategy.md)
**Purpose:** Testing approach, test suites, and quality metrics

**Key Topics:**
- Unit testing strategy for Lambda functions
- Integration testing with mocked AWS services
- End-to-end testing with synthetic emails
- AI model benchmarking and accuracy metrics
- Performance testing and load simulation
- HIPAA compliance testing (PHI redaction accuracy)
- Security testing (penetration testing, vulnerability scanning)
- Test data generation and gold standard corpus

---

## 8. Key Architecture Decisions

### State Model: Orchestration vs Business Status

**IMPORTANT DISTINCTION:** The system tracks requisition progress using two parallel state models:

1. **Step Functions Orchestration States (22 total):**
   - Control flow states that manage execution logic
   - Includes Task, Choice, Pass, and End states
   - Not all orchestration states update business status
   - Internal to Step Functions, not directly user-visible

2. **PostgreSQL Business Status Values (24 total):**
   - User-facing status values in `requisition.status` enum
   - Represents requisition lifecycle for end users
   - Queryable via SQL and exposed in review UI
   - Some statuses represent outcomes of multiple orchestration states

**Example Mapping:**
- RouteReplies (Choice state) → No business status update
- ValidateEmailAuthenticity + ScanForMalware → SCANNING business status
- CreateOracleDraft → DRAFTING or DRAFT_FAILED business status

For complete mapping, see [docs/WORKFLOW_REFERENCE.md](./docs/WORKFLOW_REFERENCE.md)

---

### Lambda Functions by Category

**29 Lambda Functions (27 request-processing + 2 scheduled):**

1. **Core Processing (8):** email-ingestion-handler, phi-redaction-handler, ai-extraction-processor, attachment-text-extractor, attachment-processor, clarification-email-sender, clarification-merger, email-archiver

2. **Security (5):** email-authenticity-validator, malware-scanner, rate-limiter, virus-definition-updater, dns-cache-warmer

3. **Orchestration & Threading (6):** thread-detector, amendment-processor, approval-processor, approval-router, review-assignment-handler, state-transition-validator

4. **RBAC & Notification (3):** rbac-notification-service, sla-monitor, slack-integration-handler

5. **Data Validation (3):** schema-validator, oracle-budget-checker, vendor-sanctions-screener

6. **Oracle Integration (2):** oracle-draft-creator, oracle-status-poller

7. **Scheduled (2):** audit-trail-generator (monthly), database-archive-cleanup (quarterly)

For the canonical catalog with memory/timeout specs, see [WORKFLOW_REFERENCE.md](./docs/WORKFLOW_REFERENCE.md#lambda-function-catalog)

---

### PostgreSQL-Only Architecture

**Decision:** All structured data stored in PostgreSQL RDS (no separate cache layer)

**Benefits:**
- Simpler operations with single database technology
- ACID transactions for approval workflows and state transitions
- Unified backup/restore procedures
- Sub-10ms query performance via RDS Proxy for hot-path queries (DNS cache, rate limits)
- Cost efficiency: Single database reduces infrastructure overhead
- Relational integrity with foreign keys and complex queries

**Performance Strategy:**
- RDS Proxy for connection pooling and high-concurrency workloads
- Materialized views for frequently accessed aggregations
- Proper indexing on hot-path queries
- PostgreSQL-native TTL cleanup via EventBridge scheduled jobs

For details, see [docs/data-models.md](./docs/data-models.md)

---

## 9. Critical Pre-Implementation Requirements

**BLOCKING Items (Must Complete Before Deployment):**

1. **AWS HIPAA BAA Verification**
   - Contact AWS account team to verify HIPAA Business Associate Agreement is signed
   - Document covered services in your AWS region
   - See [docs/security/hipaa-compliance.md](./docs/security/hipaa-compliance.md)

2. **PHI Redaction Implementation**
   - Comprehend Medical integration is MANDATORY (no bypass)
   - Bedrock and Textract are NOT HIPAA BAA-eligible
   - All email content must pass through redaction before AI processing

3. **Oracle OAuth Credentials**
   - Register OAuth client in Oracle Identity Cloud
   - Store credentials in AWS Secrets Manager
   - Test basic requisition creation in Oracle sandbox

4. **AWS Service Quotas**
   - Bedrock InvokeModel: 500 req/min for Haiku, 200 req/min for Sonnet
   - Lambda concurrent execution limit (default 1000)
   - SES sending limits for notification emails

---

## 10. Document Status & Maintenance

**Completed Documents:** 21 core documents

**Documentation Structure:**
```
AI-Requisition/
├── README.md                              # Project overview and quick links
├── DOCUMENTATION-INDEX.md                 # This file
├── AI-requisition.md                      # [DEPRECATED] Original monolithic doc
├── DOCUMENTATION-REMEDIATION-PLAN.md      # Historical reference
│
├── docs/
│   ├── architecture/
│   │   ├── overview.md                    # System design and principles
│   │   ├── aws-infrastructure.md          # VPC, networking, services
│   │   └── event-flows.md                 # EventBridge schemas
│   │
│   ├── security/
│   │   ├── hipaa-compliance.md            # CRITICAL - PHI handling
│   │   └── iam-policies.md                # KMS, IAM policies
│   │
│   ├── components/
│   │   ├── email-ingestion.md             # Email reception and storage
│   │   ├── email-threading.md             # Thread detection and reply handling
│   │   ├── phi-redaction.md               # PHI redaction service
│   │   ├── ai-extraction.md               # AI/LLM extraction service
│   │   ├── data-validation.md             # Schema and business validation
│   │   ├── human-review.md                # Review UI workflow
│   │   ├── approval-workflow.md           # RBAC notifications and SLA
│   │   ├── oracle-integration.md          # Oracle API client
│   │   └── archival.md                    # Completion and archival
│   │
│   ├── operations/
│   │   ├── cost-model.md                  # Pricing and optimization
│   │   ├── observability-dashboard.md     # CloudWatch widgets, alarms, PagerDuty
│   │   └── implementation-phases.md       # 5-phase roadmap (12 weeks)
│   │
│   ├── testing/
│   │   └── strategy.md                    # Testing approach
│   │
│   ├── WORKFLOW_REFERENCE.md              # End-to-end workflow reference
│   ├── data-models.md                     # PostgreSQL schema and S3 structure
│   └── deployment.md                      # CI/CD pipeline and CDK
```

---

## 11. Quick Navigation Guide

**I need to understand...**

- **...the overall system:** Start with [README.md](./README.md) → [docs/architecture/overview.md](./docs/architecture/overview.md)
- **...the complete workflow:** [docs/WORKFLOW_REFERENCE.md](./docs/WORKFLOW_REFERENCE.md)
- **...HIPAA compliance:** [docs/security/hipaa-compliance.md](./docs/security/hipaa-compliance.md) (CRITICAL)
- **...cost and ROI:** [docs/operations/cost-model.md](./docs/operations/cost-model.md)
- **...AI extraction:** [docs/components/ai-extraction.md](./docs/components/ai-extraction.md)
- **...Oracle integration:** [docs/components/oracle-integration.md](./docs/components/oracle-integration.md)
- **...database schema:** [docs/data-models.md](./docs/data-models.md)
- **...email threading and amendments:** [docs/components/email-threading.md](./docs/components/email-threading.md)
- **...approval workflows:** [docs/components/approval-workflow.md](./docs/components/approval-workflow.md)
- **...monitoring and alerts:** [docs/operations/observability-dashboard.md](./docs/operations/observability-dashboard.md)
- **...implementation timeline:** [docs/operations/implementation-phases.md](./docs/operations/implementation-phases.md)
- **...deployment process:** [docs/deployment.md](./docs/deployment.md)

---

**Document Version:** 2.0
**Last Updated:** 2026-03-16
**Architecture Status:** Current (Unified Flow)
**Next Review:** 2026-06-16
