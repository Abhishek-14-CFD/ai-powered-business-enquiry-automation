# AI-Powered Business Enquiry Automation

An AI-assisted business enquiry management system built using **n8n, Google Gemini, Google Sheets and Gmail**.

The system automates enquiry classification, information extraction, department recommendations and email drafting, with a human approval checkpoint before customer email dispatch.

## Project Overview

Businesses receive enquiries that require classification, review, assignment and timely responses. This project demonstrates how AI and workflow automation can streamline these activities while retaining human control over customer communication.

### Key Features

- Automated enquiry intake through an n8n form.
- AI-powered enquiry classification using Google Gemini.
- Structured extraction of customer requirements and missing information.
- Recommended department and urgency identification.
- AI-generated email subject and response draft.
- Centralised enquiry tracking using Google Sheets.
- Internal Gmail notifications.
- Human approval before customer email dispatch.
- Automated email status tracking.

## System Architecture

The project consists of two interconnected workflows.

### Workflow 01 — Customer Enquiry Intake & Classification

1. Capture customer information through an n8n form.
2. Process the enquiry using Google Gemini.
3. Generate structured AI output using a Structured Output Parser.
4. Extract the enquiry summary, main requirement, missing information and recommended action.
5. Generate a suggested customer email.
6. Store the enquiry and AI output in Google Sheets.
7. Send an internal Gmail notification.

### Workflow 02 — Customer Enquiry Approval & Email Dispatch

1. Run a scheduled check every minute.
2. Retrieve enquiries from Google Sheets.
3. Filter for records with `Approval Status = Approved` and `Email Sent Status = Not Sent`.
4. Validate the conditions using an IF node.
5. Update the email status to `Sending`.
6. Send the approved draft using Gmail.
7. Update the tracker to `Sent`.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | AI-based enquiry analysis and drafting |
| Google Sheets | Enquiry database and approval tracking |
| Gmail | Internal notifications and customer email dispatch |
| Docker | Local n8n deployment |

## Enquiry Classification

The system supports the following enquiry categories:

- Product Information
- Pricing Request
- Customer Complaint
- Order Status
- Technical Support
- Other

The AI generates structured information including:

- Enquiry summary
- Main customer requirement
- Missing information
- Recommended action
- Responsible department
- Urgency
- Draft email subject
- Draft email body

## Human-in-the-Loop Approval

Customer emails are not dispatched immediately after AI processing.

A human reviewer must change the enquiry's approval status to `Approved` in Google Sheets.

The dispatch workflow processes only records satisfying both conditions:

```text
Approval Status = Approved
Email Sent Status = Not Sent
```

This creates a human review checkpoint before customer communication.

## Email Status Tracking

| Status | Description |
|---|---|
| Not Sent | Awaiting approval or dispatch |
| Sending | Email dispatch process has started |
| Sent | Gmail send operation succeeded and tracker was updated |

Records remaining in `Sending` after a failed execution require manual investigation and recovery.

## Testing and Validation

The project was tested using synthetic business enquiries.

Verified functionality includes:

- Form submission and data capture
- AI classification and structured output
- Google Sheets record creation
- Internal Gmail notifications
- Approval condition validation
- Email dispatch through Gmail
- Email status updates in Google Sheets

Test emails were successfully received in the developer's own test mailboxes.

## Future Improvements

- Automated recovery for failed email dispatches
- Stronger duplicate-send protection and idempotency
- Enhanced error handling and execution logging
- Reviewer identity and approval timestamp tracking
- Enquiry analytics and reporting dashboard
- CRM and ERP integrations

## Security and Responsible AI

- Customer email dispatch requires human approval.
- Credentials and API keys must be stored securely.
- Public examples should use synthetic customer information.
- AI-generated content should be reviewed before dispatch.
- Personal customer information must not be published in the repository.

## Project Objective

This project demonstrates practical applications of **AI-powered workflow automation, business process optimisation, structured data processing and human-in-the-loop decision-making**.

It was developed as a portfolio project focused on AI Operations, Industrial Engineering and Process Optimisation.
