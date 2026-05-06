# Workflow in Plain Language

**What it does:** Turns procurement request emails into Oracle purchase requisitions — automatically.

---

## Stage 1: Receive and Screen the Email

Someone sends an email requesting a purchase (e.g., "We need 50 surgical masks"). The system:

1. **Receives** the email
2. **Checks who sent it** — Is the sender real? Is their domain legitimate?
3. **Scans for threats** — Any viruses or malware in the email or attachments?
4. **Checks for abuse** — Is this sender flooding us with requests?
5. **Quarantines if suspicious** — If anything fails, the email is isolated. A human can review it later.

**Outcome:** Clean email moves forward. Suspicious email is locked away.

---

## Stage 2: Is This a Reply?

Before doing any heavy processing, the system checks: is this a brand-new request, or is it a reply to an existing one?

1. **Matches the email to a conversation thread** using standard email headers (the "Re:" chain)
2. **Figures out the reply's intent:**
   - **"Change my order"** (amendment) — Skip ahead, update the existing requisition
   - **"Approved"** (approval) — Skip ahead, record the approval
   - **"Here's the info you asked for"** (clarification) — Merge it into the original request
   - **Irrelevant reply** (noise) — Archive it, ignore it
3. **Brand-new email** — Continue through the full pipeline

**Outcome:** Replies take a shortcut. New emails go through the full process.

---

## Stage 3: Remove Private Health Information

This is a healthcare procurement system, so emails might contain patient names, dates of birth, or medical record numbers. Before any AI reads the content:

1. **Scan the email body and attachments** for protected health information (PHI)
2. **Replace every PHI instance** with a placeholder (e.g., "John Smith" becomes "[PHI-NAME-1]")
3. **Log what was redacted** for compliance auditing

**Outcome:** The email content is now safe for AI processing. No patient data leaks into non-compliant systems.

---

## Stage 4: AI Reads and Understands the Email

Now the AI reads the (redacted) email and decides two things:

1. **Is this actually a purchase request?** Some emails are just inquiries, spam, or FYIs.
   - **No** — Archive it. Done.
   - **Yes** — Extract the data.
2. **What's being requested?** The AI pulls out structured data: item descriptions, quantities, unit prices, supplier names, cost centers, delivery dates.
3. **How confident is the AI?** Each extracted field gets a confidence score.

**Outcome:** Either the email is discarded (not a requisition) or a structured purchase request is created with confidence scores.

---

## Stage 5: Validate and Route

The extracted data is checked against business rules:

1. **Does the data match the required format?** (Right fields, right types)
2. **Do the business rules pass?** (Valid cost center? Budget available? Supplier on file?)
3. **Route based on confidence:**
   - **High confidence (90%+)** — Proceed automatically to Oracle
   - **Medium confidence (70-90%)** — Needs manager approval first
   - **Low confidence (below 70%)** — Send to a human reviewer
   - **Missing data** — Send a clarification email back to the requester

**Outcome:** Good data goes straight through. Uncertain data gets human eyes. Incomplete data triggers a follow-up email.

---

## Stage 6: Create the Purchase Requisition in Oracle

For requests that passed validation (or were corrected by a human):

1. **Create a draft requisition** in Oracle Procurement
2. **Add line items** — each thing being purchased, with quantities and prices
3. **Attach the original email** and any supporting documents
4. **Apply Oracle-specific codes** — category, unit of measure, charge account

If Oracle's API fails, the system retries with increasing wait times. After too many failures, it marks the request as failed and alerts the team.

**Outcome:** A draft purchase requisition now exists in Oracle.

---

## Stage 7: Human Review (When Needed)

If the AI wasn't confident enough, a procurement specialist reviews the request:

1. **The request is assigned** to a reviewer based on department or cost center
2. **The reviewer sees** the original email side-by-side with the AI's extraction and confidence scores
3. **The reviewer corrects** any wrong fields, fills in missing data, or rejects the request entirely
4. **Approved corrections** go back to Oracle draft creation (Stage 6)

**Outcome:** Human fixes what the AI got wrong, or rejects invalid requests.

---

## Stage 8: Management Approval

Based on the dollar amount, the requisition needs approval from the right level of management:

1. **Determine who needs to approve** — Manager, Director, VP, or CFO depending on thresholds
2. **Notify the approver** via email, Slack, and the web app
3. **Wait for a decision** — Approve, reject, or request changes
4. **If the approver is slow** — Automatic reminders, then escalation to the next person up

**Outcome:** The requisition is approved or rejected by the appropriate authority.

---

## Stage 9: Submit to Oracle for Procurement

Once approved, the requisition is formally submitted:

1. **Final check** — Re-validate everything one last time
2. **Submit to Oracle** — The requisition enters Oracle's procurement workflow
3. **Track Oracle's progress** — The system periodically checks Oracle for status updates (processing, approved, rejected)

**Outcome:** Oracle takes over and processes the actual purchase.

---

## Stage 10: Close and Archive

When everything is done:

1. **Mark the requisition as completed** (or failed, if something went wrong)
2. **Generate a full audit trail** — Every status change, every action, timestamped
3. **Archive everything** — Email, extracted data, audit trail stored for 7 years (HIPAA requirement)
4. **Notify the original requester** with their requisition number

**Outcome:** The lifecycle is complete. Records are preserved for compliance.

---

## The Special Flows

Three things can happen at any point that interrupt the normal sequence:

**Amendments:** Someone replies to change their order ("Actually, make it 100 masks"). The system detects this at Stage 2, creates a new version of the requisition, and marks the old one as superseded.

**Clarifications:** The system emails back asking "What cost center?" The requester replies, the answer is merged in, and processing resumes from validation.

**Cancellations:** The requester (or a reviewer) can cancel a requisition at any time through the web interface.

---

## Summary in One Sentence

**An email comes in → security check → thread detection → PHI removal → AI extraction → validation → Oracle draft → human review (if needed) → management approval → Oracle submission → archive.**
