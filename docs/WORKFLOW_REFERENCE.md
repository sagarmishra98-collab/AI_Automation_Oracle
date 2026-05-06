# End-to-End Workflow Architecture Reference

**AI-Assisted Oracle Requisition Automation**

---

## Overview

This document provides a comprehensive reference of the requisition processing workflow, from email receipt to Oracle integration. Each stage shows the processing steps, system states, and AWS services involved.

---

## Workflow Stages

### Stage 1: Email Ingestion & Security Validation

**Purpose**: Receive and validate incoming procurement emails before processing.

**Steps**:
1. **Email Reception**: Capture incoming emails via AWS SES
2. **Email Authentication**: Validate sender authenticity using SPF/DKIM/DMARC checks
3. **Malware Scanning**: Scan email body and attachments for threats using ClamAV and GuardDuty
4. **Rate Limiting**: Apply token bucket algorithm to prevent abuse from suspicious senders
5. **Quarantine Handling**: Isolate suspicious emails with S3 Object Lock for manual review

**Status**: `RECEIVED`
- State entered when email first arrives in the system
- Indicates email passed initial security validation

**Services Involved**:
- Amazon SES (email ingestion)
- AWS Lambda (authentication, malware scanning, rate limiting)
- Amazon S3 (email storage with Object Lock for quarantine)
- Amazon GuardDuty (threat detection)

---

### Stage 2: Email Threading Detection

**Purpose**: Identify email conversation threads to detect amendments and approvals.

**Execution Timing**: Thread detection occurs immediately after email ingestion (Stage 1) via the `thread-detector` Lambda function. This enables intelligent routing that bypasses unnecessary processing (Security Validation through AI Extraction) for reply emails with known context.

**Steps**:
1. **Thread Identification**: Match emails using RFC 822 headers (Message-ID, In-Reply-To, References)
2. **Thread Grouping**: Group emails into threads using first Message-ID as thread root
3. **Reply Intent Classification**: Classify reply emails (AMENDMENT | APPROVAL | CLARIFICATION | NOISE)
4. **Intelligent Routing Decision**:
   - **New email (is_reply = false)**: Continue to Stage 3 (PHI Redaction)
   - **Reply email with AMENDMENT intent**: Route directly to `amendment-processor` (bypass Stages 3-5)
   - **Reply email with APPROVAL intent**: Route directly to `approval-processor` (bypass Stages 3-5)
   - **Reply email with CLARIFICATION intent**: Route directly to `clarification-merger` (bypass Stages 3-5)
   - **Reply email with NOISE intent**: Archive immediately (bypass all processing)
5. **Fallback Matching**: Use subject line + sender + date proximity for emails with missing headers

**Status**: `THREADED`
- State entered after thread relationships are established
- Contains thread_id linking related emails
- Includes reply_intent classification result

**Services Involved**:
- AWS Lambda (`thread-detector` - 256MB, 10s)
- Amazon RDS PostgreSQL (thread metadata storage)
- Amazon EventBridge (routing events based on reply_intent)

---

### Stage 3: PHI Redaction

**Purpose**: Remove Protected Health Information to ensure HIPAA compliance before AI processing.

**Execution Timing**: PHI redaction occurs after thread detection (Stage 2) and before AI processing (Stage 4). Thread detection operates on RFC 822 headers only (non-PHI metadata), while PHI redaction processes the full email body and attachments.

**Steps**:
1. **PHI Detection**: Identify PHI entities in email content using AWS Comprehend Medical
2. **Entity Redaction**: Replace detected PHI with anonymized placeholders
3. **Attachment Scanning**: Extract and redact PHI from PDF, Excel, and image attachments
4. **Redaction Audit**: Log all redaction actions with entity types and confidence scores

**Status Update**: `REDACTING` (during PHI removal) → No distinct status after completion
- PHI redaction is an internal processing stage, not a persisted requisition status
- After successful PHI removal, workflow proceeds directly to Stage 4 (AI Classification)
- Redacted content is safe for processing by non-HIPAA-eligible services (Bedrock, Textract)
- Redaction completion tracked via EventBridge event `requisition.phi.redacted` (DetailType: `PHI Redacted`)

**Services Involved**:
- AWS Comprehend Medical (PHI detection - HIPAA-eligible)
- AWS Lambda (redaction orchestration)
- Amazon S3 (redacted content storage)
- Amazon Textract (attachment text extraction)

---

### Stage 4: AI Classification & Extraction

**Purpose**: Determine if email is a requisition request and extract structured procurement data.

**Steps**:
1. **Combined Classification & Extraction**: Single Bedrock API call performs both classification and data extraction
2. **Model Selection**: Choose Claude 3 Haiku (simple) or Sonnet (complex) based on email complexity
3. **Prompt Caching**: Leverage cached system instructions and schema for faster processing
4. **Confidence Scoring**: Assign confidence scores to extracted fields for quality assessment

**Status**: `CLASSIFYING` → `EXTRACTING` (processing), then `ARCHIVED` (if non-requisition)
- `CLASSIFYING`: Classification in progress via Bedrock API call
- `EXTRACTING`: Data extraction in progress after positive classification
- `ARCHIVED`: Email classified as non-requisition (spam, inquiry, etc.) — archived immediately

**Services Involved**:
- Amazon Bedrock (Claude 3 Haiku/Sonnet with prompt caching)
- AWS Lambda (extraction orchestration)
- Amazon S3 (extracted data storage)
- Amazon Textract (attachment processing)

---

### Stage 5: Data Validation

**Purpose**: Verify extracted data meets business rules and Oracle schema requirements.

**Steps**:
1. **Schema Validation**: Check extracted JSON against Oracle Fusion Procurement schema
2. **Business Rules**: Apply cost center validation, budget availability checks, and approval thresholds
3. **Confidence Threshold**: Route low-confidence extractions (below threshold) to human review
4. **Data Enrichment**: Add default values, lookup codes, and derived fields

**Status**: `VALIDATING` → `ROUTING`, `NEEDS_CLARIFICATION`, or `REVIEWING`
- `VALIDATING`: Schema and business rule checks in progress
- `ROUTING`: Validation passed, confidence routing in progress (auto-proceed vs human review)
- `NEEDS_CLARIFICATION`: Validation failed due to missing required fields — clarification email sent
- `REVIEWING`: Routed to human review due to low confidence or validation failures

**Services Involved**:
- AWS Lambda (validation logic)
- Amazon RDS PostgreSQL (business rules and configuration)
- AWS Step Functions (workflow routing)

---

### Stage 6: Oracle Requisition Creation

**Purpose**: Create draft requisition in Oracle Fusion Cloud SaaS Procurement.

**Steps**:
1. **Draft Requisition**: Call Oracle Procurement REST API to create draft requisition
2. **Line Item Creation**: Add individual line items with quantity, unit price, and specifications
3. **Document Attachment**: Upload original email and attachments to Oracle document repository
4. **Requisition Enrichment**: Apply Oracle-specific codes (category, UOM, charge account)

**Status**: `DRAFTING` → `SUBMITTED`, `DRAFT_FAILED`, or `RETRY_PENDING`
- `DRAFTING`: Oracle Procurement REST API call in progress to create draft requisition
- `SUBMITTED`: Draft requisition successfully created in Oracle with requisition number
- `DRAFT_FAILED`: Oracle API call failed permanently after retry attempts exhausted
- `RETRY_PENDING`: Oracle API call failed transiently — exponential backoff retry scheduled

**Services Involved**:
- AWS Lambda (Oracle API client)
- AWS Secrets Manager (OAuth credentials)
- Oracle Fusion Cloud SaaS (Procurement REST API)
- Amazon RDS PostgreSQL (requisition tracking)

---

### Stage 7: Human Review Workflow

**Purpose**: Route low-confidence or failed extractions to human reviewers for correction.

**Steps**:
1. **Review Assignment**: Assign extraction to procurement specialist based on department or cost center
2. **Review UI**: Present original email, AI extraction, and confidence scores in web interface
3. **Data Correction**: Allow reviewer to modify extracted fields, add missing data, or reject requisition
4. **Approval Decision**: Reviewer approves corrected data or marks requisition as invalid

**Status**: `REVIEWING`, `REVIEW_APPROVED`, `REJECTED`
- `REVIEWING`: Reviewer actively editing extraction (entered when reviewer opens requisition)
- `REVIEW_APPROVED`: Reviewer approved corrected data for Oracle submission
- `REJECTED`: Reviewer marked requisition as invalid or duplicate

**Services Involved**:
- AWS Lambda (review assignment logic)
- Amazon RDS PostgreSQL (review queue and assignments)
- AWS AppSync (GraphQL API for real-time UI updates)
- Amazon Cognito (reviewer authentication)
- Amazon S3 (UI hosting)

---

### Stage 8: Approval Workflow (RBAC)

**Purpose**: Route draft requisitions through hierarchical approval chain based on amount thresholds.

**Steps**:
1. **Approval Routing**: Determine required approval levels based on requisition amount
2. **Multi-Channel Notification**: Send approval requests via email, Slack, and in-app notifications
3. **Approval Action**: Capture approver decision (approve, reject, request changes)
4. **Escalation Monitoring**: Track SLA compliance and escalate overdue approvals

**Status**: `APPROVAL_PENDING`, `APPROVAL_ESCALATED`, `APPROVED`, or `REJECTED`
- `APPROVAL_PENDING`: Awaiting approval at current level (manager, director, VP, or CFO based on amount thresholds defined in `approval_roles` table)
- `APPROVAL_ESCALATED`: SLA breached — approval escalated to next level in hierarchy
- `APPROVED`: All required approvals obtained
- `REJECTED`: Approver rejected the requisition

**Services Involved**:
- AWS Lambda (approval routing logic)
- Amazon RDS PostgreSQL (approval hierarchy and SLA tracking)
- Amazon SNS (email notifications)
- AWS AppSync (in-app notifications)
- Slack Webhooks (Slack notifications with interactive buttons)
- Amazon EventBridge (SLA escalation scheduler)

---

### Stage 9: Requisition Submission to Oracle

**Purpose**: Submit approved requisition to Oracle for procurement processing.

**Steps**:
1. **Final Validation**: Re-validate requisition data before submission
2. **Requisition Submission**: Call Oracle API to submit requisition for processing
3. **Acknowledgment**: Capture Oracle requisition ID and submission timestamp
4. **Status Synchronization**: Poll Oracle API to track requisition status changes

**Status**: `SUBMITTED` → `APPROVED`, `REJECTED`, `COMPLETED`, or `FAILED`
- `SUBMITTED`: Requisition submitted to Oracle, awaiting Oracle processing. Oracle-side processing status tracked via `oracle_status` column (PROCESSING, APPROVED, REJECTED) without a separate business status.
- `APPROVED`: Oracle completed requisition approval, ready for procurement
- `REJECTED`: Oracle rejected requisition due to budget, policy, or data issues
- `COMPLETED`: Oracle procurement processing finished successfully
- `FAILED`: Oracle processing failed after retry attempts exhausted

**Services Involved**:
- AWS Lambda (Oracle submission client)
- AWS Secrets Manager (OAuth credentials)
- Oracle Fusion Cloud SaaS (Procurement REST API)
- Amazon RDS PostgreSQL (status tracking)
- Amazon EventBridge (status polling scheduler)

---

### Stage 10: Completion & Archival

**Purpose**: Finalize requisition lifecycle and archive for compliance and audit.

**Steps**:
1. **Status Finalization**: Mark requisition as completed or failed based on final outcome
2. **Audit Trail Export**: Generate complete audit log of all state transitions and actions
3. **Archive to S3**: Move completed requisition data to S3 Intelligent-Tiering for long-term storage
4. **Notification**: Send completion notification to requestor with requisition number

**Status**: `COMPLETED`, `FAILED`, `ARCHIVED`
- `COMPLETED`: Requisition successfully processed end-to-end
- `FAILED`: Requisition failed at any stage after retry attempts exhausted
- `ARCHIVED`: Requisition data archived to S3 for compliance retention

**Services Involved**:
- AWS Lambda (archival orchestration)
- Amazon RDS PostgreSQL (audit trail queries)
- Amazon S3 (long-term archival storage)
- Amazon SNS (completion notifications)

---

## Complete State Model

**IMPORTANT:** This section describes the 25 business status values tracked in the PostgreSQL `requisition_status` enum (24 original + THREADED). These are distinct from the 22 Step Functions orchestration states that control execution flow. See the [State Mapping](#orchestration-to-business-status-mapping) section below for how these two state models relate to each other.

The system tracks requisitions through 25 distinct business status values across their lifecycle:

### Initial State
1. **RECEIVED** - Email received and ingested into system

### Threading State
2. **THREADED** - Email identified as a reply in an existing thread (set by thread-detector Lambda before routing by reply intent)

### Security & Processing States
3. **SCANNING** - Malware detection and email authentication in progress
4. **REDACTING** - PHI redaction in progress
5. **CLASSIFYING** - Email classification in progress
6. **EXTRACTING** - AI extraction in progress
7. **VALIDATING** - Schema and business rules validation in progress
8. **ROUTING** - Confidence-based routing decision in progress

### Review States
9. **NEEDS_CLARIFICATION** - Missing data, clarification email sent to requester
10. **REVIEWING** - Human review in progress
11. **REVIEW_APPROVED** - Human reviewer approved corrected data

### Oracle Draft States
12. **DRAFTING** - Oracle draft creation in progress
13. **DRAFT_FAILED** - Oracle API error during draft creation
14. **RETRY_PENDING** - In DLQ awaiting retry after transient failure
15. **SUBMITTED** - Submitted to Oracle for processing

### Approval States
16. **APPROVAL_PENDING** - Awaiting approval at current hierarchy level
17. **APPROVAL_ESCALATED** - SLA exceeded, escalated to higher authority

### Terminal States
18. **COMPLETED** - Successfully completed end-to-end
19. **APPROVED** - Oracle approved requisition
20. **REJECTED** - Oracle or human rejected requisition (set by Stage 7 human review, Stage 8 RBAC approval, or Stage 9 Oracle polling)
21. **FAILED** - Processing error after retry exhaustion
22. **CANCELLED** - User cancelled requisition via UI or API
23. **SUPERSEDED** - Replaced by amended version
24. **QUARANTINED** - Malware or spoofing detected
25. **ARCHIVED** - Non-requisition email archived, or completed requisition archived for retention

---

## Orchestration to Business Status Mapping

The following table maps the 22 Step Functions orchestration states to the 25 PostgreSQL business status values:

| Step Functions Orchestration State | Business Status Value(s) | Notes |
|-----------------------------------|-------------------------|-------|
| **1. IngestMetadata** (Pass) | RECEIVED | Initial email ingestion |
| **2. DetectThread** (Lambda) | THREADED (if reply detected) | Sets THREADED for reply emails; new emails pass through unchanged |
| **3. RouteReplies** (Choice) | *(no status change)* | Decision point for reply routing, no status change |
| **4. ValidateEmailAuthenticity** (Lambda) | SCANNING | Start of security checks |
| **5. ScanForMalware** (Lambda) | SCANNING | Continues security checks, or QUARANTINED if malware detected |
| **6. StoreEmail** (Lambda) | *(no status change)* | Internal storage operation |
| **7. RedactPHI** (Lambda) | REDACTING | PHI removal in progress |
| **8. ExtractDataWithClassification** (Lambda) | CLASSIFYING → EXTRACTING | Combined classification and extraction step |
| **9. RouteBasedOnClassification** (Choice) | ARCHIVED (if not requisition) | Routes non-requisitions to archive |
| **10. ValidateSchema** (Lambda) | VALIDATING | Schema validation in progress |
| **11. ValidateBusiness** (Lambda) | VALIDATING → NEEDS_CLARIFICATION (if missing data) | Business rules validation |
| **12. ComputeConfidence** (Pass) | *(no status change)* | Internal confidence calculation |
| **13. ChoiceRouting** (Choice) | ROUTING | Decision point based on confidence score |
| **14. CreateOracleDraft** (Lambda) | DRAFTING → DRAFT_FAILED (on error) | Oracle draft creation with retry |
| **15. SubmitToOracle** (Lambda) | SUBMITTED | Requisition submitted to Oracle |
| **16. AssignApprovalRole** (Lambda) | APPROVAL_PENDING | RBAC approval workflow initiated (SUBMITTED → APPROVAL_PENDING) |
| **17. TrackApproval** (Lambda) | *(no status change)* | Internal approval tracking |
| **18. MonitorSLA** (Lambda) | APPROVAL_ESCALATED (on SLA breach) | SLA monitoring and escalation |
| **19. SendNotifications** (Lambda) | *(no status change)* | Notification delivery |
| **20. CheckEscalation** (Lambda) | *(no status change)* | Escalation logic check |
| **21. MonitorOracleStatus** (Lambda) | APPROVED, REJECTED, or COMPLETED | Final Oracle status polling |
| **22. Success** (End) | *(final status already set)* | Terminal workflow state |
| **HandleFailure** (Error handler) | FAILED or RETRY_PENDING | Error routing to DLQ |

### Additional Business Statuses Not Directly Mapped

Some business statuses are set by specialized Lambda functions outside the main state machine flow:

| Business Status | Set By | Context |
|----------------|--------|---------|
| **REVIEWING** | review-assignment-handler Lambda | When low-confidence extraction routed to human review |
| **REVIEW_APPROVED** | Human reviewer via AppSync API | When reviewer approves corrected extraction |
| **CANCELLED** | User via UI or API | Manual cancellation by requester |
| **SUPERSEDED** | amendment-processor Lambda | When amendment email creates new requisition version |

### State Model Summary

- **22 Step Functions orchestration states**: Control execution flow (Task, Choice, Pass, End states)
- **25 PostgreSQL business status values**: Track requisition lifecycle for user visibility (24 original + THREADED)
- **Not all orchestration states update business status**: Pass states and some Choice states are internal
- **Some business statuses skip orchestration states**: Amendments and cancellations have specialized handlers

For detailed state machine flow, see [Architecture Overview](./architecture/overview.md#orchestration-pattern).

---

## Lambda Function Catalog

The system comprises **27 Lambda functions** organized into 7 functional categories:

### Core Processing (8 functions)
1. **email-ingestion-handler** (512MB, 60s) - SES email ingestion and initial parsing
2. **phi-redaction-handler** (512MB, 60s) - PHI detection and redaction using Comprehend Medical
3. **ai-extraction-processor** (512MB, 120s) - Combined classification + extraction via Bedrock Claude
4. **attachment-text-extractor** (1GB, 120s) - Textract OCR for PDF/image attachments
5. **attachment-processor** (512MB, 90s) - Attachment validation and metadata extraction
6. **clarification-email-sender** (256MB, 30s) - Sends clarification requests to email senders
7. **clarification-merger** (256MB, 30s) - Merges clarification responses into requisitions
8. **email-archiver** (256MB, 30s) - Archives non-requisition emails to S3

### Security Layer (5 functions)
9. **email-authenticity-validator** (512MB, 60s) - SPF/DKIM/DMARC validation with scoring
10. **malware-scanner** (3GB, 300s) - ClamAV + GuardDuty malware detection
11. **rate-limiter** (256MB, 30s) - Token bucket rate limiting per sender/domain
12. **virus-definition-updater** (512MB, 120s) - Daily ClamAV signature updates
13. **dns-cache-warmer** (256MB, 15s) - Pre-populates DNS cache for SPF/DKIM lookups

### Orchestration & Threading (6 functions)
14. **thread-detector** (256MB, 10s) - RFC 822 email threading and reply intent classification
15. **amendment-processor** (256MB, 30s) - Processes amendment emails, creates new requisition versions
16. **approval-processor** (256MB, 30s) - Processes approval emails from threaded replies
17. **approval-router** (256MB, 15s) - RBAC-based approval routing (MANAGER/DIRECTOR/VP/CFO)
18. **review-assignment-handler** (256MB, 30s) - Assigns low-confidence extractions to human reviewers (includes queue management)
19. **state-transition-validator** (256MB, 15s) - Validates state transitions against allowed paths

### RBAC & Notification (3 functions)
20. **rbac-notification-service** (512MB, 60s) - Multi-channel notifications (Email, Slack, In-app)
21. **sla-monitor** (512MB, 60s) - Tracks SLA compliance and triggers escalations
22. **slack-integration-handler** (256MB, 30s) - Processes Slack interactive button responses

### Data Validation (3 functions)
23. **schema-validator** (256MB, 30s) - Validates extracted JSON against Oracle Fusion Procurement schema
24. **oracle-budget-checker** (256MB, 30s) - Validates budget availability via Oracle Budget API
25. **vendor-sanctions-screener** (256MB, 30s) - Screens vendors against OFAC/sanctions lists

### Oracle Integration (2 functions)
26. **oracle-draft-creator** (512MB, 60s) - Creates draft requisitions via Oracle REST API
27. **oracle-status-poller** (256MB, 30s) - Polls Oracle for requisition status updates

### Archival Support (2 scheduled functions)
- **audit-trail-generator** (512MB, 120s) - Monthly cron: generates 7-year compliance audit trail exports
- **database-archive-cleanup** (256MB, 60s) - Quarterly cron: removes archived records past retention window

> **Note:** `audit-trail-generator` and `database-archive-cleanup` are scheduled (cron) functions, not part of the request-processing pipeline. The 27 numbered functions above handle live request processing. Including the 2 scheduled functions, the total deployment is **29 Lambda functions**. Some component docs reference `human-review-queue-manager` — this is queue management logic within `review-assignment-handler`, not a separate deployment.

**Total Lambda Compute Cost:** $45.50/month at 6,000 emails/month baseline

For detailed Lambda configurations, see [Architecture Overview](./architecture/overview.md#lambda-functions) and [Deployment Guide](../deployment.md#lambda-deployment).

---

## AWS Services Summary

### Core Services
- **Amazon Bedrock** - AI classification and extraction using Claude 3 models
- **AWS Lambda** - Serverless compute for all processing logic (27 request-processing + 2 scheduled = 29 total, see catalog above)
- **AWS Step Functions** - Workflow orchestration (22 orchestration states)
- **Amazon RDS PostgreSQL** - Relational database for requisition data and audit trails
- **Amazon S3** - Email storage, redacted content, attachments, long-term archival

### Integration Services
- **Amazon SES** - Email ingestion and sender notifications
- **Oracle Fusion Cloud SaaS** - Procurement REST API integration

### Security & Compliance
- **AWS Comprehend Medical** - PHI detection and redaction (HIPAA-eligible)
- **Amazon Textract** - Document and image text extraction
- **AWS KMS** - Encryption key management
- **AWS Secrets Manager** - Credential storage for Oracle
- **Amazon GuardDuty** - Threat detection

### Observability & Monitoring
- **Amazon CloudWatch** - Metrics, logs, dashboards, and alarms
- **AWS X-Ray** - Distributed tracing
- **Amazon EventBridge** - Event routing and SLA escalation

### Notifications & Approvals
- **Amazon SNS** - Email notifications
- **AWS AppSync** - GraphQL API for real-time in-app updates
- **Slack Webhooks** - Slack notifications with interactive approval buttons

---

## Key Workflow Characteristics

### Event-Driven Architecture
- All stages triggered by EventBridge events
- Asynchronous processing with SQS buffering
- Dead Letter Queues for failure handling

### State Transitions
- Step Functions workflow: 22 orchestration states (control flow)
- Business status tracking: 24 status values in PostgreSQL enum (requisition lifecycle)
- Average 15 state transitions per requisition in Step Functions
- Automatic retry with exponential backoff for transient failures
- Circuit breaker pattern for Oracle API failures

### Security & Compliance
- Mandatory PHI redaction before AI processing
- All data encrypted at rest (KMS) and in transit (TLS)
- Complete audit trail for all state transitions and actions
- HIPAA-compliant data handling

### Intelligent Routing
- Dynamic model selection (Haiku vs Sonnet) based on email complexity
- Confidence-based routing to human review
- Hierarchical approval routing based on amount thresholds
- SLA-based escalation for overdue approvals

### Error Handling
- Quarantine for suspicious emails with Object Lock
- Failed extractions routed to human review
- Oracle API failures trigger circuit breaker and retry scheduler
- All failures tracked and alerted via CloudWatch

---

**Document Version**: 1.0
**Last Updated**: 2026-03-15
**Status**: Current
