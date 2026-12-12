# AI-Powered Business Enquiry Automation

An AI-assisted business enquiry management system built using **n8n, Google Gemini, Google Sheets and Gmail**.

The solution automates enquiry intake, AI-based classification, information extraction, department recommendations and email drafting, while retaining human approval before customer email dispatch.

## Project Overview

Businesses receive enquiries that require classification, review, assignment and timely responses.

This project demonstrates how AI and workflow automation can streamline these activities through two connected workflows while retaining human control over customer communication.

## Key Features

- Automated enquiry intake through an n8n form.
- AI-powered enquiry classification using Google Gemini.
- Structured extraction of customer requirements and missing information.
- Recommended actions and responsible department identification.
- AI-generated customer email subject and body.
- Centralised enquiry tracking using Google Sheets.
- Human approval checkpoint before customer email dispatch.
- Automated internal Gmail notifications.
- Customer email dispatch after approval.
- Separate approval and email dispatch status tracking.
- Dispatch attempt timestamp recording.
- Gmail Message ID capture after successful dispatch.
- Manual recovery tracking for interrupted dispatch operations.

## System Architecture

The project consists of two interconnected workflows.

### Workflow 01 — Enquiry Intake and AI Classification

**Objective:** Automate the collection, classification and initial processing of incoming business enquiries.

**Workflow process:**

1. Customer submits an enquiry through the n8n form.
2. Basic LLM Chain processes the submitted enquiry.
3. Google Gemini analyses the enquiry.
4. Structured Output Parser formats the AI-generated response.
5. Google Sheets stores the original enquiry and AI-generated information.
6. Gmail sends an internal notification.

**Architecture:**

```text
Customer Form
     |
     v
Basic LLM Chain
     |
     +---- Google Gemini
     |
     +---- Structured Output Parser
     |
     v
Google Sheets
     |
     v
Internal Gmail Notification
```

### Workflow 02 — Human Approval and Email Dispatch

**Objective:** Send customer email responses only after human approval.

**Workflow process:**

1. Schedule Trigger checks the Google Sheets tracker every minute.
2. Google Sheets retrieves enquiries marked Approved and Not Sent.
3. IF node validates both approval conditions.
4. Approved records are updated to Sending.
5. The dispatch attempt timestamp is recorded.
6. Gmail sends the prepared customer email.
7. After successful Gmail execution, Google Sheets captures the Gmail Message ID and updates the email status to Sent.

**Architecture:**

```text
Schedule Trigger
       |
       v
Get Rows from Google Sheets
       |
       v
IF: Approved AND Not Sent
       |
       +---- No ----> Wait for Next Check
       |
       +---- Yes
                |
                v
         Update Status: Sending
                |
                v
         Record Dispatch Timestamp
                |
                v
         Gmail: Send Customer Email
                |
                v
         Capture Gmail Message ID
                |
                v
         Update Status: Sent
```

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

The Google Sheets tracker contains **22 columns** and acts as the central record for incoming enquiries.

It stores:

- Customer information
- Company and enquiry details
- AI-generated enquiry summaries
- Main customer requirements
- Missing information
- Recommended actions
- Responsible departments
- Draft email subject and body
- Urgency and submission timestamp
- Approval status
- Reviewer information and review date
- Email dispatch status
- Dispatch attempt timestamp
- Gmail Message ID
- Recovery notes

### Approval and Email Status Tracking

The tracker maintains separate statuses for human approval and email dispatch.

**Approval Status:**
- Pending
- Approved

**Email Sent Status:**
- Not Sent
- Sending
- Sent

This separation helps distinguish human approval from the actual email dispatch process.

## Human-in-the-Loop Design

The system uses AI to support enquiry analysis and email drafting, but customer communication remains subject to human approval.

The reviewer can examine the generated information and email draft before changing the approval status to Approved.

Only records that meet the approval conditions are processed by the email dispatch workflow.

This approach helps maintain human oversight and reduces unintended customer communication.

## Testing and Validation

The workflows were tested using synthetic business enquiries.

### Verified Operations

- Enquiry form submission.
- AI classification and structured output generation.
- Google Sheets record creation.
- Internal Gmail notifications.
- Department recommendation tests.
- Approval condition validation.
- Email status transition to Sending.
- Customer email dispatch through Gmail.
- Successful update of the email status to Sent.
- Receipt of test emails in the developer's own test mailboxes.

The dispatch timestamp and Gmail Message ID mappings have been configured in the respective Google Sheets update nodes. Their updated end-to-end behaviour remains subject to a fresh controlled verification.

## Error Handling and Reliability

The workflow uses a status-based safeguard to reduce duplicate email dispatch.

Before Gmail dispatch, the record is marked as Sending and the dispatch attempt timestamp is recorded.

After successful Gmail execution, the workflow captures the Gmail Message ID and updates the email status to Sent.

Records marked Sending are excluded from normal scheduled processing.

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
- Automatic retries are intentionally disabled to reduce duplicate-send risk.

## Future Improvements

- Dedicated error logging and execution monitoring.
- Safer recovery workflows with human verification.
- Improved dispatch audit trails.
- Enhanced approval history and reviewer tracking.
- Enquiry analytics dashboard using Power BI.
- Operational performance reporting.
- Integration with additional business communication channels.

## Project Documentation

- [Workflow Documentation](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/docs/workflow-documentation.md)
- [Workflow Architecture](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/docs/workflow-architecture.md)
- [Enquiry Tracker](https://github.com/Abhishek-14-CFD/ai-powered-business-enquiry-automation/blob/main/AI_Customer_Enquiry_Tracker.xlsx)

## Project Structure

```text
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
```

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
