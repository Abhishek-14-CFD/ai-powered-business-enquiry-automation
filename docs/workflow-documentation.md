# Workflow Documentation

## 1. Overview

The AI-Powered Business Enquiry Automation project consists of two n8n workflows that manage the intake, analysis, approval and email dispatch of business enquiries.

The workflows use Google Gemini for AI-based enquiry processing, Google Sheets for record management and approval tracking, and Gmail for notifications and customer communication.

The system separates AI-assisted enquiry processing from customer communication through a human approval process.

## 2. Workflow 01 — Customer Enquiry Intake & Classification

### Objective

Automate the initial processing of incoming business enquiries and generate structured information to support their review.

### Workflow sequence

**On form submission**

- Captures customer details and enquiry information.

**Basic LLM Chain**

- Processes the submitted enquiry using Google Gemini.
- Analyses the enquiry and generates structured information.

**Google Gemini Chat Model**

- Provides the language model used by the LLM Chain.

**Structured Output Parser**

- Structures the AI response into the expected output format.

**Append row in sheet**

- Stores customer details, AI analysis, recommendations and email drafts in Google Sheets.

**Send a message**

- Sends an internal Gmail notification about the new enquiry.

### Generated information

- Enquiry category
- Enquiry summary
- Main requirement
- Missing information
- Recommended action
- Responsible department
- Urgency
- Draft email subject
- Draft email body

### Expected result

A structured enquiry record is created in the Google Sheets tracker, ready for human review and approval.

## 3. Workflow 02 — Customer Enquiry Approval & Email Dispatch

### Objective

Automate the dispatch of customer email drafts only after the enquiry has received human approval.

### Workflow sequence

**Schedule Trigger**

- Checks the tracker every minute.

**Get row(s) in sheet**

- Retrieves records from the Google Sheets enquiry tracker.
- Filters for approved enquiries whose email status is `Not Sent`.

**IF**

- Checks that the approval status is `Approved`.
- Checks that the email status is `Not Sent`.
- Both conditions must be satisfied for the email dispatch path to continue.

**Update row in sheet1**

- Changes the email status to `Sending` before dispatch.
- Records the dispatch attempt timestamp in the tracker.

**Send a message**

- Sends the approved email draft using Gmail.

**Update row in sheet**

- Changes the email status to `Sent` after successful Gmail execution.
- Captures the Gmail Message ID returned by the Gmail node.

### Approval conditions

- Approval Status = `Approved`
- Email Sent Status = `Not Sent`

Both conditions must be satisfied for the email dispatch path to continue.

### Email status lifecycle

| Status | Meaning |
|---|---|
| Not Sent | Awaiting approval or dispatch |
| Sending | Dispatch process has started |
| Sent | Gmail send operation succeeded and the tracker was updated |

## 4. Human-in-the-Loop Process

The system separates AI-assisted processing from customer communication.

The AI generates the classification, recommendations and draft response. A human reviewer checks the information and changes the approval status in Google Sheets.

Only approved records are eligible for the email dispatch workflow.

This approach retains human oversight over outgoing customer communication and prevents AI-generated drafts from being sent without human approval.

## 5. Google Sheets Data Structure

The enquiry tracker contains **22 columns** organised around the following information:

- Customer information
- Enquiry details
- AI-generated analysis
- Recommended handling
- Email draft content
- Urgency and submission time
- Human approval
- Reviewer identity and review date
- Email dispatch status
- Dispatch attempt timestamp
- Gmail Message ID
- Recovery notes

### Additional dispatch and recovery fields

| Column | Field | Purpose |
|---|---|---|
| T | Dispatch Attempted At | Records when the dispatch process was initiated. |
| U | Gmail Message ID | Stores the Gmail message identifier returned after successful email dispatch and subsequent tracker update. |
| V | Recovery Notes | Documents manual investigation and recovery decisions. |

The tracker provides a central record of each enquiry and its processing state.

## 6. Error Handling and Operational Considerations

The current workflow uses a status-based safeguard to reduce duplicate email dispatch.

Before Gmail dispatch, the record is marked as `Sending` and the dispatch attempt timestamp is recorded.

After successful Gmail execution, the workflow captures the Gmail Message ID and updates the email status to `Sent`.

If an execution fails after the record is marked as `Sending`, the record may require manual investigation.

### Current operational safeguards

- Records marked `Sending` are excluded from normal scheduled processing.
- Dispatch attempt timestamps support manual investigation.
- Gmail Message IDs are captured after successful Gmail execution.
- Recovery decisions can be documented in the Recovery Notes field.
- Automatic retries are intentionally disabled to reduce duplicate-send risk.

The implementation does not guarantee exactly-once email delivery.

See Section 9 for the manual recovery procedure and reliability limitations.

## 7. Testing

The workflows were tested with synthetic business enquiries.

### Verified operations

- Form submission
- Gemini-based classification
- Structured output generation
- Google Sheets record creation
- Internal Gmail notification
- Approval condition checking
- Email status transition to `Sending`
- Gmail email dispatch
- Final status update to `Sent`

Test emails were received in the developer's own test mailboxes.

The dispatch timestamp and Gmail Message ID mappings have also been configured in the respective Google Sheets update nodes. Their updated end-to-end behaviour remains subject to a fresh controlled verification.

## 8. Security Considerations

- Do not publish API keys, OAuth tokens or credentials.
- Use synthetic customer information in public examples.
- Review AI-generated content before approving customer communication.
- Keep private workflow credentials outside exported workflow files.
- Do not expose personal customer data in screenshots or repository files.
- Keep customer email dispatch subject to explicit human approval.

## 9. Failure Recovery and Duplicate-Dispatch Protection

### Dispatch safeguards

Workflow 02 follows this sequence:

1. Retrieve enquiries where Approval Status is `Approved` and Email Sent Status is `Not Sent`.
2. Update the record to `Sending` before Gmail dispatch.
3. Record the dispatch attempt timestamp.
4. Send the approved customer email through Gmail.
5. After successful Gmail execution, capture the Gmail Message ID and update Email Sent Status to `Sent`.

Records marked `Sending` are excluded from normal scheduled processing, reducing the risk of automatic duplicate dispatch.

### Manual recovery procedure

If a record remains in `Sending`:

1. Do not automatically retry the email.
2. Check Gmail's Sent folder using the recipient, subject and dispatch attempt timestamp.
3. If the email is confirmed as sent, manually update the tracker to `Sent` and document the recovery decision in Recovery Notes.
4. If reliable evidence confirms the email was not sent, a reviewer may reset the status to `Not Sent` after investigation.
5. Record the investigation and recovery decision in the tracker.

### Reliability limitation

This design reduces duplicate-dispatch risk but does not guarantee exactly-once email delivery.

If Gmail accepts an email but the final Google Sheets update fails, the record may remain in `Sending`, and the Gmail Message ID may not be stored in the tracker.

Manual verification is therefore required before any recovery action.

Automatic retries are intentionally disabled to avoid blindly resending emails that Gmail may already have accepted.

The system relies on human investigation for interrupted dispatch operations rather than claiming fully automated failure recovery.
