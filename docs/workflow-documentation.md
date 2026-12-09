# Workflow Documentation

## 1. Overview

The AI-Powered Business Enquiry Automation project consists of two n8n workflows that manage the intake, analysis, approval and email dispatch of business enquiries.

The workflows use Google Gemini for AI-based enquiry processing, Google Sheets for record management and approval tracking, and Gmail for notifications and customer communication.

---

## 2. Workflow 01 — Customer Enquiry Intake & Classification

### Objective

Automate the initial processing of incoming business enquiries and generate structured information to support their review.

### Workflow sequence

1. **On form submission**
   - Captures customer details and enquiry information.

2. **Basic LLM Chain**
   - Processes the submitted enquiry using Google Gemini.
   - Analyses the enquiry and generates structured information.

3. **Google Gemini Chat Model**
   - Provides the language model used by the LLM Chain.

4. **Structured Output Parser**
   - Structures the AI response into the expected output format.

5. **Append row in sheet**
   - Stores customer details, AI analysis, recommendations and email drafts in Google Sheets.

6. **Send a message**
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

A structured enquiry record is created in the Google Sheets tracker, ready for human review.

---

## 3. Workflow 02 — Customer Enquiry Approval & Email Dispatch

### Objective

Automate the dispatch of customer email drafts only after the enquiry has received human approval.

### Workflow sequence

1. **Schedule Trigger**
   - Checks the tracker every minute.

2. **Get row(s) in sheet**
   - Retrieves records from the Google Sheets enquiry tracker.
   - Filters for approved enquiries whose email status is Not Sent.

3. **IF**
   - Checks that the approval status is Approved.
   - Checks that the email status is Not Sent.

4. **Update row in sheet1**
   - Changes the email status to Sending before dispatch.

5. **Send a message**
   - Sends the approved email draft using Gmail.

6. **Update row in sheet**
   - Changes the email status to Sent after successful Gmail execution.

### Approval conditions

```text
Approval Status = Approved
Email Sent Status = Not Sent
```

Both conditions must be satisfied for the email dispatch path to continue.

### Email status lifecycle

| Status | Meaning |
|---|---|
| Not Sent | Awaiting approval or dispatch |
| Sending | Dispatch process has started |
| Sent | Gmail send operation succeeded and tracker was updated |

---

## 4. Human-in-the-Loop Process

The system separates AI-assisted processing from customer communication.

The AI generates the classification, recommendations and draft response. A human reviewer checks the information and changes the approval status in Google Sheets.

Only approved records are eligible for the email dispatch workflow.

This approach retains human oversight over outgoing customer communication.

---

## 5. Google Sheets Data Structure

The enquiry tracker contains 19 columns organised around:

- Customer information
- Enquiry details
- AI-generated analysis
- Recommended handling
- Email draft content
- Urgency and submission time
- Human approval
- Email dispatch status

The tracker provides a central record of each enquiry and its processing state.

---

## 6. Error Handling and Operational Considerations

The current workflow marks a record as Sending before attempting Gmail dispatch.

If an execution fails after this update, the record may remain in Sending and require manual investigation.

Additional improvements planned:

- Automatic failure recovery
- Duplicate-send protection
- Execution error logging
- Retry handling
- Reviewer identity and approval timestamp tracking

The current implementation should not be described as providing guaranteed exactly-once email delivery.

---

## 7. Testing
The workflows were tested with synthetic business enquiries.

Verified operations include:

Form submission

Gemini-based classification

Structured output generation

Google Sheets record creation

Internal Gmail notification

Approval condition checking

Email status transition to Sending

Gmail email dispatch

Final status update to Sent

Test emails were received in the developer's own test mailboxes.

## 8. Security Considerations

Do not publish API keys, OAuth tokens or credentials.

Use synthetic customer information in public examples.

Review AI-generated content before approving customer communication.

Keep private workflow credentials outside exported workflow files.

Do not expose personal customer data in screenshots or repository files.
