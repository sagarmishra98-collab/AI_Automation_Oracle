# AI Requisition Automation — Email to Oracle ERP

An AI-powered system that reads procurement request emails, understands what's being asked for, and automatically creates draft requisitions in Oracle Fusion Cloud — without anyone typing a single field.

---

## The Problem

The procurement team at GHX was processing 30 requisitions a month entirely by hand. Someone emails a request. Someone else reads it, figures out what it means, opens Oracle, and fills in a dozen fields. Then it goes through approvals. Then it's done.

That process took 10 hours a week of manual work. It was slow, inconsistent, and completely dependent on whoever happened to be available. With volume growing, it wasn't going to scale.

---

## What This Does

1. **Receives emails** via AWS SES (Simple Email Service)
2. **Classifies each email** into one of three buckets: new requisition request, approval needed, or just an FYI
3. **Extracts the data** using Claude (Anthropic's AI) via Amazon Bedrock — pulls out item, quantity, price, supplier, requester, dates, etc.
4. **Creates a draft requisition** in Oracle Fusion Cloud automatically via REST API
5. **Routes for human review** if the AI isn't confident enough (below 90% confidence threshold)
6. **Sends notifications** through email and Slack at each stage

The result: what used to take hours now happens in under 5 minutes, automatically.

---

## Results

| Metric | Before | After |
|---|---|---|
| Requisitions per month | 30 | 90 (3x volume) |
| Manual processing time | 10 hrs/week | 2 hrs/week |
| Time reduction | — | **80%** |
| Classification accuracy | — | **91%** |
| Compliance errors | — | **Zero** |

---

## My Role

I led this project end-to-end as Program and Operations Analyst at GHX. I'm not a software engineer — but I owned the full product lifecycle:

**What I did:**
- Identified the problem and built the business case
- Gathered requirements from procurement, finance, and engineering teams
- Designed the 3-phase implementation plan (email classification → Oracle integration → approval workflow automation)
- Defined the confidence threshold model (>90% auto-process, 70-90% human review, <70% fully manual)
- Wrote field mapping specs for all Oracle requisition fields
- Coordinated technical feasibility, integration testing, UAT, and go-live
- Built the analytics dashboard to track accuracy, cycle time, and lead-time-to-close
- Used Claude Code (AI-assisted coding) for implementation support

---

## Architecture

```
Incoming Email
      ↓
  AWS SES (receive)
      ↓
  AWS S3 (store raw email)
      ↓
  AWS Lambda (trigger)
      ↓
  Email Classifier
  (NEW_REQUISITION / APPROVAL_REQUEST / CONFIRMATION_FYI)
      ↓
  Amazon Bedrock / Claude (AI extraction)
  → Pulls: item, quantity, price, supplier, requester, dates, BU
      ↓
  Confidence check
  ├── >90%: Auto-create Oracle draft
  ├── 70-90%: Human review queue
  └── <70%: Manual processing
      ↓
  Oracle Fusion Cloud REST API
  (Creates draft requisition)
      ↓
  Approval workflow + notifications
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Email ingestion | AWS SES |
| Storage | AWS S3 |
| Compute | AWS Lambda (Python 3.12) |
| AI/ML | Amazon Bedrock (Claude 3 Haiku + Sonnet) |
| Database | Amazon RDS PostgreSQL 15 |
| ERP integration | Oracle Fusion Cloud REST API (OAuth 2.0) |
| Analytics | SQL + Snowflake |
| Notifications | AWS SNS + Slack |

---

## The Human-in-the-Loop Design Decision

Early testing showed Claude was classifying at ~75% accuracy — not good enough for financial compliance. Rather than waiting for the model to improve, I designed a confidence threshold system:

- **Above 90%:** Fully automated — Oracle draft created without human touch
- **70–90%:** Flagged for quick human review before submitting
- **Below 70%:** Treated as fully manual — AI helps but human drives

This let us go live faster, maintain zero compliance violations, and build user trust over time. Accuracy improved to 91% as the system learned from feedback.

The lesson: in high-stakes workflows, **exposing AI uncertainty is a feature, not a bug**.

---

## Implementation Phases

**Phase 1 (Weeks 1-3):** Core email processing — classification, AI extraction, database, end-to-end pipeline

**Phase 2 (Weeks 4-6):** Human review UI and approval routing

**Phase 3 (Weeks 7-8):** Multi-level approval workflow (Manager → Director → VP → CFO based on amount)

**Phase 4 (Week 9):** Observability dashboard

**Phase 5 (Weeks 10-12):** Production hardening, load testing, deployment

---

## Key Product Decisions

**Why confidence thresholds instead of full automation?**
Finance and compliance risk. A wrong Oracle entry isn't just an embarrassment — it can trigger audit flags. Human-in-the-loop for uncertain cases was non-negotiable until accuracy was proven.

**Why Claude over a rules-based classifier?**
Requisition emails are messy. People write them in wildly different ways. A rules-based system would require constant maintenance. Claude understands intent, not just keywords.

**Why build this vs. buy?**
No off-the-shelf tool integrated cleanly with our specific Oracle tenant configuration, email domain, and approval hierarchy. Custom was faster than making a product fit.

---

## Status

Live in production at GHX. Processing 90 requisitions/month with 80% less manual effort.

---

## What I'd Build Next

- **Slack slash command** — `/check-req status R100107757` to query any requisition without opening Oracle
- **Smart supplier matching** — flag when a requested supplier isn't on the approved vendor list before submission
- **Anomaly detection** — alert when an email requests something significantly above historical spend for that category
- **Self-improving prompts** — use reviewer corrections to automatically improve extraction accuracy over time
