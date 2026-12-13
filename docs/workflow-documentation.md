# Workflow Documentation

## 1. Overview

The AI-Powered Business Enquiry Automation project consists of two n8n workflows that manage the intake, analysis, approval and email dispatch of business enquiries.

The workflows use Google Gemini for AI-based enquiry processing, Google Sheets for record management and approval tracking, and Gmail for notifications and customer communication.

The system separates AI-assisted processing from customer communication through a human approval process.

## 2. Workflow 01 — Customer Enquiry Intake & Classification

### Objective

Automate the initial processing of incoming business enquiries and generate structured information to support their review.

### Workflow sequence

**On form submission**
- Captures customer details and enquiry information.

**Basic LLM Chain**
- Processes the submitted enquiry using Google Gemini.
- Uses the configured prompt to analyse the enquiry and generate structured information.

**Google Gemini Chat Model**
- Provides the language model connected to the LLM Chain's model input.

**Structured Output Parser**
- Connects to the LLM Chain's output-parser input and structures the generated response.

**Append row in sheet**
- Stores customer details, AI analysis, recommendations and email drafts in Google Sheets.
- Sets the initial approval status to Pending and email status to Not Sent.

**Send a message**
- Sends an internal Gmail notification about the new enquiry.

### Generated information

- Enquiry summary
- Main requirement
- Missing information
- Recommended action
- Responsible department
- Draft email subject
- Draft email body

The enquiry category and urgency are supplied through the form fields.

### Current limitation

The current workflow invokes AI processing before appending the enquiry to Google Sheets. If the LLM Chain or parser fails, the raw enquiry may not be stored in the tracker. Persisting the raw submission before AI processing is a planned improvement.

## 3. Workflow 02 — Customer Enquiry Approval & Email Dispatch

### Objective

Automate the dispatch of customer email drafts only after the enquiry has received human approval.

### Workflow sequence

**Schedule Trigger**
- Runs every minute.
- The workflow is currently inactive and must remain inactive until reliability testing is complete.

**Get row(s) in sheet**
- Retrieves records from the Google Sheets enquiry tracker.
- Filters for Approval Status = Approved AND Email Sent Status = Not Sent.

**IF**
- Rechecks that the approval status is Approved.
- Rechecks that the email status is Not Sent.
- Both conditions must be satisfied for the email dispatch path to continue.
- The false branch has no downstream action; the next scheduled execution checks again.

**Update row in sheet1**
- Changes the email status to Sending before dispatch.
- Records the dispatch attempt timestamp.

**Send a message**
- Sends the prepared email draft using Gmail.

**Update row in sheet**
- Is configured to change the email status to Sent after successful Gmail execution.
- Is configured to capture the Gmail Message ID returned by the Gmail node.
- The latest end-to-end write-back of these fields still requires controlled verification.

### Approval conditions

- Approval Status = Approved
- Email Sent Status = Not Sent

Both conditions must be satisfied for the email dispatch path to continue.

### Separate status lifecycles

**Approval Status**

| Status | Meaning |
|---|---|
| Pending | Awaiting human review and approval |
| Approved | Marked as approved by a human reviewer |

**Email Sent Status**

| Status | Meaning |
|---|---|
| Not Sent | No customer email has been dispatched for this record |
| Sending | Dispatch process has started |
| Sent | Gmail send operation succeeded and the tracker was updated |

## 4. Human-in-the-Loop Process

The system separates AI-assisted processing from customer communication.

The AI generates the classification, recommendations and draft response. A human reviewer checks the information and changes the approval status in Google Sheets.

Only records that meet the dispatch workflow's approval and email-status conditions are eligible for processing.

The current workflow checks the Approved status but does not yet enforce a non-empty reviewer name or review date in its IF conditions.

## 5. Google Sheets Data Structure

The portfolio enquiry tracker contains **22 columns** organised around customer information, enquiry details, AI-generated analysis, recommended handling, email drafts, urgency, submission time, human approval, reviewer identity and review date, email dispatch status, dispatch attempt timestamp, Gmail Message ID and recovery notes.

### Additional dispatch and recovery fields

| Column | Field | Purpose |
|---|---|---|
| T | Dispatch Attempted At | Records when the dispatch process was initiated. |
| U | Gmail Message ID | Stores the Gmail message identifier returned after successful email dispatch and subsequent tracker update. |
| V | Recovery Notes | Documents manual investigation and recovery decisions. |

The current Workflow 01 append mapping initializes the enquiry and AI fields, Approval Status and Email Sent Status. Reviewer and recovery fields are populated during later review or dispatch operations.

## 6. Error Handling and Operational Considerations

The current workflow uses a status-based safeguard to reduce duplicate email dispatch.

Before Gmail dispatch, the record is marked as Sending and the dispatch attempt timestamp is recorded.

After successful Gmail execution, the final Google Sheets node is configured to capture the Gmail Message ID and update the email status to Sent.

If an execution fails after the record is marked as Sending, the record may require manual investigation.

### Current operational safeguards

- Records marked Sending are excluded from normal scheduled retrieval because the Get Rows filter selects only Not Sent.
- The IF node rechecks both approval and email status conditions.
- Dispatch attempt timestamps support manual investigation.
- The final update node is configured to capture Gmail Message IDs.
- Recovery decisions can be documented in the Recovery Notes field.
- Workflow 02 has no configured automatic Gmail retry path.

### Current limitations

- Both Update Row nodes match records using row_number, not a stable unique Enquiry ID.
- The workflow export has no Loop Over Items node; multi-record and partial-failure behaviour needs controlled testing.
- There is no explicit error branch or dedicated error-notification path in the inspected workflow.
- A record can remain in Sending after a failed or interrupted execution.
- The system does not guarantee exactly-once email delivery.
- A Gmail send may succeed even if the final Google Sheets update fails, leaving the record in Sending without a stored Message ID.

### Retry behaviour

The Workflow 01 Basic LLM Chain has retry-on-failure enabled in its current configuration. This does not mean Workflow 02 automatically retries customer email dispatch. Automatic Gmail resend is intentionally avoided because Gmail may already have accepted a message when a later step fails.

See Section 9 for the manual recovery procedure and reliability limitations.

## 7. Testing

The workflows have been exercised with synthetic business enquiries.

### Previously exercised operations

- Form submission
- Gemini-based classification
- Structured output generation
- Google Sheets record creation
- Internal Gmail notification
- Department recommendation tests
- Approval condition checking
- Email status transition to Sending
- Gmail customer email dispatch to a developer-controlled test mailbox

### Verification still required

- Fresh end-to-end verification that the final Google Sheets update sets Email Sent Status to Sent.
- Fresh verification that the Gmail Message ID is written to the correct tracker row.
- Fresh verification that the dispatch attempt timestamp is retained as intended.
- Controlled tests for multiple eligible rows, partial failures and overlapping schedule executions.

The final update node contains mappings for the Sent status and Gmail Message ID, but configuration alone is not proof of a successful end-to-end write-back.

## 8. Security Considerations

- Do not publish API keys, OAuth tokens or credentials.
- Use synthetic customer information in public examples.
- Review AI-generated content before approving customer communication.
- Keep private workflow credentials outside exported workflow files.
- Sanitise spreadsheet URLs, webhook identifiers, credential references, instance metadata and other private configuration before publishing exports.
- Do not expose personal customer data in screenshots or repository files.
- Keep customer email dispatch subject to explicit human approval.

## 9. Failure Recovery and Duplicate-Dispatch Protection

### Dispatch safeguards

Workflow 02 follows this sequence:

1. Retrieve enquiries where Approval Status is Approved and Email Sent Status is Not Sent.
2. Recheck both conditions in the IF node.
3. Update the record to Sending before Gmail dispatch.
4. Record the dispatch attempt timestamp.
5. Send the prepared customer email through Gmail.
6. After successful Gmail execution, the final update node is configured to capture the Gmail Message ID and update Email Sent Status to Sent.

Records marked Sending are excluded from normal scheduled retrieval, reducing ordinary repeat processing.

### Manual recovery procedure

If a record remains in Sending:

1. Do not automatically retry the email.
2. Check Gmail's Sent folder using the recipient, subject and dispatch attempt timestamp.
3. If the email is confirmed as sent, manually update the tracker to Sent and document the recovery decision in Recovery Notes.
4. If reliable evidence confirms the email was not sent, a reviewer may reset the status to Not Sent after investigation.
5. Record the investigation and recovery decision in the tracker.

### Reliability limitations

This design reduces duplicate-dispatch risk but does not guarantee exactly-once email delivery.

If Gmail accepts an email but the final Google Sheets update fails, the record may remain in Sending, and the Gmail Message ID may not be stored in the tracker.

The current implementation uses row_number for matching updates. Sorting or inserting rows during execution can make this matching fragile.

The current workflow export does not contain a Loop Over Items node. Multi-record processing, partial failures and overlapping scheduled executions must be tested before activation.

Manual verification is required before any recovery action. Automatic Gmail retries are intentionally avoided to prevent blindly resending emails that Gmail may already have accepted.

The system relies on human investigation for interrupted dispatch operations rather than claiming fully automated failure recovery.
