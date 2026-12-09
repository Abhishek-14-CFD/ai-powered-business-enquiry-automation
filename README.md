
# AI-Powered Business Enquiry Automation

An AI-assisted business enquiry management system built using n8n, Google Gemini, Google Sheets and Gmail.

The solution automates enquiry intake, AI-based classification, information extraction, department recommendations and email drafting, while retaining human approval before customer email dispatch.

## Project Overview

Businesses receive enquiries through different channels and need to classify, review, assign and respond to them efficiently.

This project demonstrates how AI and workflow automation can streamline that process through two connected workflows.

## Key Features

- Automated enquiry intake through an n8n form.
- AI-powered enquiry classification using Google Gemini.
- Structured extraction of customer requirements and missing information.
- Recommended actions and responsible department identification.
- AI-generated customer email drafts.
- Centralised enquiry tracking using Google Sheets.
- Human approval checkpoint before customer email dispatch.
- Automated Gmail notifications and approved email delivery.
- Email status tracking: Pending, Sending, Sent and Not Sent.

## System Architecture

The project contains two workflows:

### Workflow 01 — Enquiry Intake and AI Classification

1. Customer submits an enquiry through the form.
2. Basic LLM Chain processes the enquiry.
3. Google Gemini analyses the submitted information.
4. Structured Output Parser formats the AI response.
5. Google Sheets stores the enquiry and generated draft.
6. Gmail sends an internal notification.

### Workflow 02 — Human Approval and Email Dispatch

1. Schedule Trigger checks the Google Sheets tracker.
2. The workflow retrieves approved enquiries that are not yet sent.
3. IF node validates the approval conditions.
4. The record is marked as Sending.
5. Gmail sends the customer email.
6. The tracker is updated to Sent.

## Technology Stack

| Technology | Application |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI-based enquiry analysis |
| Basic LLM Chain | Language model orchestration |
| Structured Output Parser | Structured AI output |
| Google Sheets | Data storage and approval tracking |
| Gmail | Email notifications and dispatch |
| GitHub | Version control and documentation |

## Project Structure

```text
ai-powered-business-enquiry-automation/
│
├── README.md
├── AI_Customer_Enquiry_Tracker.xlsx
│
└── docs/
    ├── workflow-documentation.md
    └── workflow-architecture.md
```

## Testing and Validation

The workflows were tested using synthetic business enquiries.

Verified operations include:

- Enquiry form submission.
- AI classification and structured output generation.
- Google Sheets record creation.
- Internal Gmail notifications.
- Approval condition validation.
- Email dispatch through Gmail.
- Successful update of the email status to Sent.

## Human-in-the-Loop Design

AI supports enquiry analysis and email drafting, but customer communication remains subject to human approval.

This design helps maintain oversight, reduce unintended communication and support a controlled automation process.

## Current Limitations

- Failed email dispatches may require manual recovery.
- A record can remain in Sending if the final Sheets update fails.
- Exactly-once email delivery is not guaranteed.
- Error recovery and automated retry handling are planned improvements.

## Future Improvements

- Automated error handling and retry mechanisms.
- Stronger duplicate-send prevention.
- Approval audit trail and reviewer tracking.
- Enquiry analytics dashboard.
- Enhanced monitoring and reporting.
- Integration with additional business communication channels.

## Documentation

- [Workflow Documentation](docs/workflow-documentation.md)
- [Workflow Architecture](docs/workflow-architecture.md)

## Author

**Abhishek A A**

M.Sc. Industrial Engineering Student | AI Automation | Process Optimisation | Industrial AI

GitHub: [Abhishek-14-CFD](https://github.com/Abhishek-14-CFD)
