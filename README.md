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
- Email status tracking: Pending, Sending, Sent and Not Sent.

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
3. IF node validates the approval conditions.
4. Approved records are updated to Sending.
5. Gmail sends the prepared customer email.
6. Google Sheets updates the email status to Sent.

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
         Gmail: Send Customer Email
                |
                v
         Update Status: Sent
```

## Workflow Screenshots

### Workflow 01 — Enquiry Intake and AI Classification

![Workflow 01 - Enquiry Intake](docs/screenshots/workflow-01-enquiry-intake.png)

### Workflow 02 — Human Approval and Email Dispatch

![Workflow 02 - Approval and Email Dispatch](docs/screenshots/workflow-02-approval-dispatch.png)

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

The Google Sheets tracker acts as the central record for incoming enquiries.

It stores:

- Customer information
- Company and enquiry details
- AI-generated enquiry summaries
- Main customer requirements
- Missing information
- Recommended actions
- Responsible departments
- Draft email subject and body
- Urgency
- Approval status
- Reviewer information
- Email dispatch status

## Human-in-the-Loop Design

The system uses AI to support enquiry analysis and email drafting, but customer communication remains subject to human approval.

The reviewer can examine the generated information and email draft before changing the approval status to Approved.

Only records that meet the approval conditions are processed by the email dispatch workflow.

This approach helps maintain human oversight and reduces unintended customer communication.

## Testing and Validation

The workflows were tested using synthetic business enquiries.

Verified operations include:

- Enquiry form submission.
- AI classification and structured output generation.
- Google Sheets record creation.
- Internal Gmail notifications.
- Department recommendation tests.
- Approval condition validation.
- Customer email dispatch through Gmail.
- Successful update of the email status to Sent.

## Current Limitations

- Failed email dispatches may require manual recovery.
- A record can remain in Sending if the final Google Sheets update fails.
- Exactly-once email delivery is not guaranteed.
- Automated error recovery and retry handling are not yet implemented.

## Future Improvements

- Automated error handling and retry mechanisms.
- Stronger duplicate-send prevention.
- Approval audit trail and reviewer tracking.
- Enquiry analytics dashboard.
- Enhanced monitoring and reporting.
- Integration with additional business communication channels.

## Project Documentation

- [Workflow Documentation](docs/workflow-documentation.md)
- [Workflow Architecture](docs/workflow-architecture.md)
- [Enquiry Tracker](AI_Customer_Enquiry_Tracker.xlsx)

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
        ├── workflow-02-approval-dispatch.png
        └── Screenshots for project workflows
```

## Author

**Abhishek A A**

M.Sc. Industrial Engineering Student

Areas of Interest:
- Industrial AI
- AI Workflow Automation
- Process Optimisation
- Data Analytics
- Industrial Engineering

GitHub: [Abhishek-14-CFD](https://github.com/Abhishek-14-CFD)

---

*This project is developed as a practical demonstration of AI-assisted business process automation, workflow orchestration and human-in-the-loop system design.*
