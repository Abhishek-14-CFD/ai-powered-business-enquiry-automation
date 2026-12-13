# AI-Powered Business Enquiry Automation

An AI-assisted business enquiry management system built using **n8n, Google Gemini, Google Sheets and Gmail**.

The solution automates enquiry intake, AI-based analysis, structured information extraction, department recommendations and email drafting, while retaining human approval before customer email dispatch.

## Project Overview

Businesses receive enquiries that require classification, review, assignment and timely responses.

This project demonstrates how AI and workflow automation can streamline these activities through two connected workflows while retaining human control over customer communication.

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
- Dispatch attempt timestamp recording.
- Gmail Message ID write-back configured in the final update node.
- Manual recovery guidance for interrupted dispatch operations.

## System Architecture

The project consists of two interconnected workflows.

### Workflow 01 — Enquiry Intake and AI Classification

**Objective:** Automate the collection, classification and initial processing of incoming business enquiries.

**Workflow process:**

1. Customer submits an enquiry through the n8n form.
2. The Basic LLM Chain processes the submitted enquiry.
3. Google Gemini provides the language model for the chain.
4. The Structured Output Parser formats the generated response through the chain's parser input.
5. Google Sheets stores the original enquiry and AI-generated information.
6. Gmail sends an internal notification.

**Architecture:**

~~~mermaid
flowchart LR
    A["Customer Form"] --> B["Basic LLM Chain"]
    M["Google Gemini"] -. "Model input" .-> B
    P["Structured Output Parser"] -. "Output parser input" .-> B
    B --> C["Google Sheets"]
    C --> D["Internal Gmail Notification"]
~~~

### Workflow 02 — Human Approval and Email Dispatch

**Objective:** Send customer email responses only after human approval.

**Workflow process:**

1. Schedule Trigger checks the Google Sheets tracker every minute.
2. Google Sheets retrieves enquiries marked Approved and Not Sent.
3. IF node rechecks both conditions using AND logic.
4. Eligible records are updated to Sending.
5. The dispatch attempt timestamp is recorded.
6. Gmail sends the prepared customer email.
7. The final Google Sheets node is configured to update the status to Sent and capture the Gmail Message ID.

**Architecture:**

~~~mermaid
flowchart TD
    A["Schedule Trigger"] --> B["Get matching rows"]
    B --> C{"Approved AND Not Sent?"}
    C -->|True| D["Mark Sending"]
    D --> E["Gmail: Send customer email"]
    E --> F["Mark Sent and save Message ID"]
    C -->|False| G["No dispatch in this execution"]
~~~

The false branch has no downstream action. Eligible records are checked again during the next scheduled execution.

## Workflow Screenshots

### Workflow 01 — Enquiry Intake and AI Classification

[Workflow 01 - Enquiry Intake](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/docs/screenshots/workflow-01-enquiry-intake.png)

![Workflow 01 - Enquiry Intake](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/raw/main/docs/screenshots/workflow-01-enquiry-intake.png)

### Workflow 02 — Human Approval and Email Dispatch

[Workflow 02 - Approval and Email Dispatch](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/docs/screenshots/workflow-02-approval-dispatch.png)

![Workflow 02 - Approval and Email Dispatch](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/raw/main/docs/screenshots/workflow-02-approval-dispatch.png)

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

The portfolio tracker contains **22 columns** and acts as the central record for incoming enquiries.

It stores customer information, enquiry details, AI-generated analysis, recommendations, email drafts, urgency, submission timestamp, approval status, reviewer information, email dispatch status, dispatch attempt timestamp, Gmail Message ID and recovery notes.

### Separate status tracking

**Approval Status:** Pending, Approved

**Email Sent Status:** Not Sent, Sending, Sent

This separation distinguishes human approval from the actual email dispatch process.

## Human-in-the-Loop Design

The system uses AI to support enquiry analysis and email drafting, but customer communication remains subject to human approval.

The reviewer can examine the generated information and email draft before changing the approval status to Approved.

Workflow 02 checks for both Approval Status = Approved and Email Sent Status = Not Sent before entering the dispatch path. The current workflow does not yet enforce a non-empty reviewer name or review date in its IF conditions.

## Testing and Validation

The workflows have been exercised using synthetic business enquiries.

### Previously exercised operations

- Enquiry form submission.
- AI classification and structured output generation.
- Google Sheets record creation.
- Internal Gmail notifications.
- Department recommendation tests.
- Approval condition validation.
- Email status transition to Sending.
- Customer email dispatch through Gmail to a developer-controlled test mailbox.

### Verification still required

The final Google Sheets update node is configured to set the email status to Sent and capture the Gmail Message ID. Fresh controlled end-to-end verification of these write-backs is still required. The dispatch timestamp mapping also needs fresh verification.

## Error Handling and Reliability

The workflow uses a status-based safeguard to reduce duplicate email dispatch.

Before Gmail dispatch, the record is marked as Sending and the dispatch attempt timestamp is recorded. After successful Gmail execution, the final Sheets update is configured to capture the Gmail Message ID and update the email status to Sent.

Records marked Sending are excluded from normal scheduled retrieval.

### Manual Recovery Procedure

If a record remains in Sending:

1. Do not automatically retry the email.
2. Check Gmail's Sent folder using the recipient, subject and dispatch attempt timestamp.
3. If the email is confirmed as sent, manually update the tracker to Sent and document the recovery decision.
4. If reliable evidence confirms the email was not sent, a reviewer may reset the status to Not Sent after investigation.
5. Record the investigation and recovery decision in Recovery Notes.

### Current Limitations

- Failed or interrupted email dispatches may require manual investigation.
- A record can remain in Sending if the final Google Sheets update fails.
- Exactly-once email delivery is not guaranteed.
- The Gmail Message ID may not be recorded if the final tracker update fails.
- Both Workflow 02 update nodes currently match using row_number, not a stable unique Enquiry ID.
- The current workflow export has no Loop Over Items node; multi-record and partial-failure behaviour requires controlled testing.
- No explicit error branch or dedicated error-notification path is configured in the inspected workflow.
- Workflow 02 is currently inactive and should remain inactive until reliability testing is complete.

### Retry Behaviour

The Workflow 01 Basic LLM Chain has retry-on-failure enabled in its current configuration. This is separate from customer email dispatch. Workflow 02 has no configured automatic Gmail retry path; automatic resend is avoided because Gmail may have accepted a message even if a later step fails.

## Future Improvements

- Add a stable unique Enquiry ID and use it for all tracker updates.
- Persist the raw enquiry before AI processing.
- Test and implement safe one-at-a-time dispatch handling.
- Add explicit error logging, monitoring and recovery notifications.
- Verify final Gmail Message ID and timestamp write-back.
- Strengthen approval audit controls and record-change checks.
- Add a reproducible setup guide and synthetic test suite.
- Build an enquiry analytics dashboard using Power BI.
- Add operational performance reporting.

## Project Documentation

- [Workflow Documentation](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/docs/workflow-documentation.md)
- [Workflow Architecture](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/docs/workflow-architecture.md)
- [Enquiry Tracker](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/AI_Customer_Enquiry_Tracker.xlsx)

## Project Structure

~~~text
ai-powered-business-enquiry-automation/
│
├── README.md
├── AI_Customer_Enquiry_Tracker.xlsx
│
└── docs/
    ├── workflow-documentation.md
    ├── workflow-architecture.md
    │
    └── screenshots/
        ├── workflow-01-enquiry-intake.png
        └── workflow-02-approval-dispatch.png
~~~

## Author

**Abhishek A A**

M.Sc. Industrial Engineering Student

**Areas of Interest:**

- Industrial AI
- AI Workflow Automation
- Process Optimisation
- Data Analytics
- Industrial Engineering

GitHub: [Abhishek-14-CFD](https://github.com/Abhishek-14-CFD)

---

*This project is developed as a practical demonstration of AI-assisted business process automation, workflow orchestration and human-in-the-loop system design.*
