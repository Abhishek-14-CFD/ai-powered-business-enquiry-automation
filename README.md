# Nexora Industrial GmbH — AI-Powered Business Enquiry Automation

**Nexora Industrial GmbH is a fictional organisation created solely for this portfolio demonstration.** It does not represent a claim of company registration, commercial operations or an official business email domain.

An AI-assisted business enquiry management system built using **n8n, Google Gemini, Google Sheets and Gmail**.

The solution automates enquiry intake, AI-based analysis, structured information extraction, department recommendations and email drafting, while retaining human approval before customer email dispatch.

## Brand Identity

- **Organisation:** Nexora Industrial GmbH (fictional demonstration brand)
- **Positioning:** Premium industrial technology
- **Tagline:** Engineering Tomorrow's Industry.
- **Palette:** Navy `#14283F`, slate `#24445D`, teal `#38B9C8`, light grey `#E8EEF2`, white `#FFFFFF`.

The brand is used only to make this portfolio demonstration coherent. It is not a representation of a verified registered business, and the connected Gmail account is a personal test account rather than an official Nexora mailbox.

## Project Overview

Businesses receive enquiries that require classification, review, assignment and timely responses. This project demonstrates how AI and workflow automation can streamline these activities through two connected workflows while retaining human control over customer communication.

## Key Features

- Automated enquiry intake through an n8n form.
- AI-powered enquiry analysis using Google Gemini.
- Structured extraction of customer requirements and missing information.
- Recommended actions and responsible department identification.
- AI-generated customer email subject and body.
- Centralised enquiry tracking using Google Sheets.
- Human approval checkpoint before customer email dispatch.
- Automated internal Gmail notifications.
- Customer email dispatch after approval.
- Separate approval and email dispatch status tracking.
- Unique Enquiry ID used for Workflow 02 row matching.
- Dispatch attempt timestamp and Gmail Message ID fields.
- Read-back verification of the Sending status before Gmail dispatch.
- Manual recovery guidance for interrupted dispatch operations.

## System Architecture

The project consists of two interconnected workflows.

### Workflow 01 — Nexora Business Enquiry Intake and AI Classification

1. Customer submits an enquiry through the n8n form.
2. The Basic LLM Chain processes the submission using Google Gemini.
3. The Structured Output Parser structures the response through the chain's parser input.
4. Google Sheets stores the original enquiry and AI-generated information.
5. Gmail sends an internal notification.

The Gemini Chat Model and Structured Output Parser are supporting subnodes of the Basic LLM Chain, not sequential downstream steps.

### Workflow 02 — Nexora Customer Enquiry Approval & Email Dispatch

1. A Schedule Trigger checks the tracker every minute when the workflow is active.
2. Google Sheets retrieves the first matching row with Approval Status = Approved and Email Sent Status = Not Sent.
3. An IF node rechecks both conditions.
4. The record is matched by Enquiry ID and updated to Sending; the dispatch attempt timestamp is recorded.
5. A second Google Sheets read-back checks the same Enquiry ID and Sending status.
6. IF1 allows Gmail only when the read-back status is Sending.
7. Gmail sends the draft to the original enquiry's email address.
8. Gmail has separate success and error outputs. The success path updates the tracker to Sent and stores the Gmail Message ID. The error path updates the tracker to Failed and writes recovery guidance; it does not automatically retry. The supplied live export does not explicitly clear Gmail Message ID; the sanitised public export adds an empty mapping as a documented portability correction.

The read-back step is a consistency check, not an atomic lock. It does not eliminate overlapping-execution races.

## Workflow Screenshots

### Workflow 01 — Nexora Business Enquiry Intake and AI Classification

[Workflow 01 - Enquiry Intake](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/docs/screenshots/workflow-01-enquiry-intake.png)

![Workflow 01 - Enquiry Intake](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/raw/main/docs/screenshots/workflow-01-enquiry-intake.png)

### Workflow 02 — Nexora Customer Enquiry Approval & Email Dispatch

[Workflow 02 - Approval and Email Dispatch](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/docs/screenshots/Workflow%2002%20%E2%80%94%20Approval%20%26%20Email%20Dispatch.png)

![Workflow 02 - Approval and Email Dispatch](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/raw/main/docs/screenshots/Workflow%2002%20%E2%80%94%20Approval%20%26%20Email%20Dispatch.png)

## Technology Stack

| Technology | Application |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI-based enquiry analysis |
| Basic LLM Chain | Language model orchestration |
| Structured Output Parser | Structured AI output |
| Google Sheets | Data storage and approval tracking |
| Gmail | Internal notifications and customer email dispatch |
| GitHub | Version control and project documentation |

## Google Sheets Enquiry Tracker

The live Google Sheets tracker has **23 columns (A–W)**. The public, sanitised Excel demonstration workbook is a separate downloadable artefact; its exact schema should be checked against the workbook before assuming it mirrors every live operational column. It stores customer and enquiry information, AI-generated analysis, recommendations, email drafts, urgency, submission timestamp, approval status, reviewer information, email dispatch status and recovery information.

The final four columns are:

| Column | Field |
|---|---|
| T | Dispatch Attempted At |
| U | Gmail Message ID |
| V | Recovery Notes |
| W | Enquiry ID |

**Approval Status:** Pending, Approved, Rejected.

**Email Sent Status:** Not Sent, Sending, Sent, Failed.

## Human-in-the-Loop Design

AI supports enquiry analysis and email drafting, but customer communication remains subject to human approval. Workflow 02 checks for Approval Status = Approved and Email Sent Status = Not Sent before entering the dispatch path.

The current workflow does not enforce a non-empty reviewer name or review date in its IF conditions.

## Testing and Validation

Workflow 01 has been exercised with synthetic enquiries, including form submission, AI classification, Google Sheets record creation, internal Gmail notifications and department-routing test cases.

**Workflow 02 end-to-end test — 14 December 2026:** one explicitly approved synthetic enquiry (ENQ-192) was dispatched to a developer-controlled test mailbox. The n8n execution succeeded; the test email was received; and the tracker showed Email Sent Status = Sent with a dispatch timestamp and Gmail Message ID populated. Workflow 02 was then deactivated.

Additional controlled tests on 15 December 2026 exercised the multi-record queue, rejection filtering, Gmail failure handling and manual recovery. ENQ-200 and ENQ-201 were approved test records; the queue test showed both reaching Sent, while ENQ-198 remained Rejected and was excluded. A deliberate missing-recipient test for ENQ-201 produced a Gmail error and successfully routed the record to Failed with recovery notes. After correcting the test recipient, the user manually reset the record to Not Sent and reported a successful recovery send with a new Gmail Message ID. The final post-recovery tracker row was not independently re-verified from a screenshot. These tests do not establish exactly-once delivery or safe concurrent execution.

## Error Handling and Reliability

### Manual Recovery Procedure

If a record remains in Sending:

1. Do not automatically retry or reset the email.
2. Inspect the relevant n8n execution and Gmail Sent folder using recipient, subject and dispatch attempt timestamp.
3. If the email is confirmed as sent, manually update the tracker to Sent, record the Gmail Message ID if available, and document the evidence in Recovery Notes.
4. If reliable evidence confirms the email was not sent, a reviewer may reset the status to Not Sent after investigation and document the reason.
5. If the outcome is uncertain, leave the record in Sending and investigate. Do not risk a duplicate customer email.

The Failed status is for investigation, not an automatic resend instruction.

### Current Limitations

- The read-back check is not an atomic lock; overlapping scheduled executions can still race.
- Returning only the first matching row does not prevent overlapping runs.
- A record can remain in Sending after an interrupted execution.
- Gmail may accept a message even if the final Sheets update fails.
- Exactly-once email delivery is not guaranteed.
- Gmail errors are routed to a dedicated Mark Email as Failed Google Sheets update. This records a failure state and recovery note; it is not an automated retry.
- ENQ-192 verified a successful single-record send and tracker write-back. Later tests exercised queue handling, rejection exclusion, failure-state write-back and a manually initiated recovery send; evidence strength varies by test.
- Workflow 02 is currently inactive. Keep it inactive except during explicitly authorised, controlled tests.

### Retry Behaviour

The Workflow 01 Basic LLM Chain has retry-on-failure enabled. Workflow 02's Gmail node has Retry On Fail disabled and On Error set to Continue (using error output), routing failures to Mark Email as Failed. Automatic Gmail resend is avoided because Gmail may already have accepted a message when a later step fails.

## Future Improvements

- Implement and test a concurrency safeguard stronger than a read-back check.
- Verify the final ENQ-201 recovery tracker row and preserve a separate test log.
- Evaluate a stronger concurrency safeguard before any routine activation.
- Add operator alerting for Failed and stuck Sending records.
- Persist the raw enquiry before AI processing.
- Strengthen approval audit controls and record-change checks.
- Add explicit error monitoring and recovery notifications.
- Add a reproducible setup guide and synthetic test suite.
- Build an enquiry analytics dashboard using Power BI.

## Project Documentation

- [Workflow Documentation](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/docs/workflow-documentation.md)
- [Workflow Architecture](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/docs/workflow-architecture.md)
- [Sanitised Enquiry Tracker](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/AI_Customer_Enquiry_Tracker_Nexora_Sanitized.xlsx)
- [Sanitised n8n Workflow Exports](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/workflow-exports/Nexora_Sanitized_n8n_Workflow_Exports.zip)

## Project Structure

~~~text
ai-powered-business-enquiry-automation/
├── README.md
├── AI_Customer_Enquiry_Tracker_Nexora_Sanitized.xlsx
├── workflow-exports/
│   └── Nexora_Sanitized_n8n_Workflow_Exports.zip
└── docs/
    ├── workflow-documentation.md
    ├── workflow-architecture.md
    └── screenshots/
        ├── workflow-01-enquiry-intake.png
        └── Workflow 02 — Approval & Email Dispatch.png
~~~

## Author

**Abhishek A A**

M.Sc. Industrial Engineering Student

**Areas of Interest:** Industrial AI, AI Workflow Automation, Process Optimisation, Data Analytics and Industrial Engineering.

GitHub: [Abhishek-14-CFD](https://github.com/Abhishek-14-CFD)

---

*This project is developed as a practical demonstration of AI-assisted business process automation, workflow orchestration and human-in-the-loop system design.*


### Export audit — 15 December 2026

The supplied n8n exports were inspected: Workflow 01 contains 6 nodes and is marked active; Workflow 02 contains 9 nodes and is marked inactive. The exports contain credential references and a live Google Sheets document identifier, so public copies must remove those bindings and replace the sheet identifier with a setup placeholder. Workflow 01 also contains a hard-coded internal notification recipient, which must be replaced with a user-configured placeholder in the public export.

A discrepancy was identified in the supplied Workflow 02 export: the **Mark Email as Failed** update writes Failed, preserves the dispatch-attempt timestamp and adds recovery notes, but does not explicitly clear the Gmail Message ID. The sanitised portfolio export adds an empty Gmail Message ID mapping to prevent a stale ID being retained. This is a correction to the portable export only; the live n8n workflow has not been changed or re-verified. Apply the same mapping in the live node and export again if the live configuration is intended to match the portfolio copy.
