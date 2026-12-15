# Nexora Industrial GmbH — Workflow Documentation

**Nexora Industrial GmbH is a fictional portfolio demonstration brand, positioned as premium industrial technology.** The proposed tagline is “Engineering Tomorrow's Industry.” Brand palette: navy `#14283F`, slate `#24445D`, teal `#38B9C8`, light grey `#E8EEF2` and white `#FFFFFF`. The connected Gmail account is a personal test account, not an official Nexora business mailbox.

## 1. Overview

The Nexora Industrial GmbH — AI-Powered Business Enquiry Automation project uses two n8n workflows to manage enquiry intake, AI-assisted analysis, human review and customer email dispatch.

The stack uses Google Gemini, Google Sheets and Gmail. Customer communication is kept behind a human approval step.

## 2. Workflow 01 — Nexora Customer Enquiry Intake & Classification

### Objective

Capture business enquiries, analyse them and prepare structured information for human review.

### Workflow sequence

1. **On form submission** captures customer and enquiry information.
2. **Basic LLM Chain** processes the submission using Google Gemini.
3. **Google Gemini Chat Model** supplies the language model through the chain's model input.
4. **Structured Output Parser** structures the response through the chain's parser input.
5. **Append row in sheet** stores the enquiry, AI analysis and draft response in Google Sheets. The initial approval status is Pending and the email status is Not Sent. The workflow generates an Enquiry ID in the form ENQ-<execution ID>.
6. **Send a message** sends an internal Gmail notification.

### Generated information

- Enquiry summary
- Main requirement
- Missing information
- Recommended action
- Responsible department
- Draft email subject
- Draft email body

The enquiry category and urgency are supplied through the form.

### Current limitation

AI processing occurs before the enquiry is appended to Google Sheets. If the LLM Chain or parser fails, the raw submission may not be stored in the tracker. Persisting the raw submission before AI processing remains a planned improvement.

## 3. Workflow 02 — Nexora Customer Enquiry Approval & Email Dispatch

### Objective

Dispatch a prepared customer email only after a human has approved the enquiry.

### Current workflow sequence

1. **Schedule Trigger** runs every minute. Workflow 02 is currently inactive. Keep it inactive except during explicitly authorised, controlled tests.
2. **Get row(s) in sheet** filters for Approval Status = Approved AND Email Sent Status = Not Sent. The node is configured to return only the first matching row.
3. **IF** rechecks Approval Status = Approved AND Email Sent Status = Not Sent. Only its True branch continues.
4. **Update row in sheet1** matches the record using Enquiry ID, changes Email Sent Status to Sending and records Dispatch Attempted At.
5. **Get row(s) in sheet1** reads the same Enquiry ID again and filters for Email Sent Status = Sending. It is also configured to return only the first matching row.
6. **IF1** checks that the read-back status is Sending. Only its True branch connects to Gmail; the False branch has no downstream action.
7. **Send Customer Email** sends the draft using Gmail. The recipient, subject and body expressions reference the original enquiry row. Retry On Fail is OFF and On Error is Continue (using error output).
8. **Success output — Mark Email as Sent:** matches by Enquiry ID, changes Email Sent Status to Sent and stores the Gmail Message ID returned by Gmail.
9. **Error output — Mark Email as Failed:** matches by Enquiry ID, changes Email Sent Status to Failed, preserves the dispatch-attempt timestamp and writes a recovery note. The supplied live export does not explicitly clear Gmail Message ID; the sanitised public export adds an empty mapping as a documented portability correction. This branch records the failure for human investigation; it does not retry the email.

The read-back step verifies that the tracker shows Sending before Gmail is called. It is a useful consistency check, but it is not an atomic lock and does not eliminate overlapping-execution races.

### Approval conditions

- Approval Status = Approved
- Email Sent Status = Not Sent

Both conditions must be satisfied.

### Separate status lifecycles

**Approval Status**

| Status | Meaning |
|---|---|
| Pending | Awaiting human review |
| Approved | Approved by a human reviewer |
| Rejected | Not approved for dispatch |

**Email Sent Status**

| Status | Meaning |
|---|---|
| Not Sent | Eligible for review or dispatch only when approval is Approved |
| Sending | Dispatch attempt has been claimed/started |
| Sent | Gmail send operation returned successfully and the tracker update was completed |
| Failed | A failure state for manual investigation; it is not an automatic retry instruction |

## 4. Human-in-the-Loop Process

The AI generates classification, recommendations and a draft response. A human reviewer must inspect the result and approve the enquiry in Google Sheets before Workflow 02 can dispatch it.

The current IF conditions check the Approved status but do not enforce a non-empty reviewer name or review date. The approval value is therefore a workflow gate, not a complete immutable audit record.

## 5. Google Sheets Data Structure

The live tracker has **23 columns (A–W)**. The final dispatch and recovery fields are:

| Column | Field | Purpose |
|---|---|---|
| T | Dispatch Attempted At | Records when the dispatch process was started. |
| U | Gmail Message ID | Stores the Gmail message identifier returned by the Gmail node after successful dispatch. |
| V | Recovery Notes | Documents investigation and manual recovery decisions. |
| W | Enquiry ID | Stable per-record identifier used by Workflow 02 for row matching and read-back. |

The Email Sent Status dropdown includes Not Sent, Sending, Sent and Failed. The Workflow 01 append mapping initializes the enquiry and AI fields, Approval Status and Email Sent Status. Reviewer and recovery fields are maintained during review or recovery.

## 6. Error Handling and Operational Considerations

### Current safeguards

- The initial Google Sheets retrieval filters for Approved AND Not Sent.
- The initial retrieval returns only the first matching row.
- The IF node rechecks both conditions.
- The first Update Row node matches by Enquiry ID and writes Sending plus a dispatch timestamp.
- A second Google Sheets read-back checks the same Enquiry ID and Sending status.
- IF1 allows Gmail only when the read-back status equals Sending.
- Gmail automatic retry is disabled and its error output is connected to Mark Email as Failed.
- The success Update Row matches by Enquiry ID and writes Sent plus the Gmail Message ID.
- The error Update Row matches by Enquiry ID and writes Failed plus a recovery note; it clears the Gmail Message ID.
- Workflow 02 is currently inactive. Keep it inactive except during explicitly authorised, controlled tests.

### Known limitations

- The Sending update followed by a read-back is not an atomic compare-and-set lock. Two overlapping scheduled executions could still read the same Not Sent record before either update is visible.
- Returning only the first matching row limits each retrieval to one item, but does not prevent overlapping executions.
- A record can remain Sending if an execution fails or stops before Gmail or before the final tracker update.
- Gmail may accept a message even if the final Google Sheets update fails. In that case the tracker can remain Sending and the Message ID may not be recorded.
- Exactly-once email delivery is not guaranteed.
- Gmail errors have a dedicated tracker-update branch, but no separate operator notification is sent.
- ENQ-192 verified the successful single-record path, including Sent status, Gmail Message ID and dispatch timestamp.
- The 15 December queue test showed ENQ-200 and ENQ-201 reaching Sent while rejected ENQ-198 was excluded.
- The deliberate invalid-recipient test routed ENQ-201 to Failed and wrote recovery notes.
- The user reported a successful manual recovery send after correcting the recipient and resetting Failed to Not Sent; the final tracker row was not independently verified from a screenshot.

### Retry behaviour

The Workflow 01 Basic LLM Chain has retry-on-failure enabled. This is separate from customer email dispatch. Workflow 02's Gmail node has Retry On Fail disabled and On Error set to Continue (using error output). The error output writes Failed and recovery guidance to the tracker. Automatic Gmail resend is intentionally avoided because Gmail may already have accepted a message even when the workflow reports an error.

## 7. Testing

### Previously exercised operations

- Form submission
- Gemini-based classification and structured output
- Google Sheets record creation
- Internal Gmail notification
- Department recommendation tests
- Approval condition checking
- Workflow 02 retrieval and IF condition inspection
- Configuration of Sending status, read-back verification and final Sent/Message ID write-back

Workflow 02 was tested on 14–15 December 2026 using synthetic enquiries and a developer-controlled test mailbox. ENQ-192 verified a successful single-record dispatch and tracker write-back. A later queue test showed ENQ-200 and ENQ-201 reaching Sent while rejected ENQ-198 was excluded. A deliberate invalid-recipient test routed ENQ-201 to Failed with recovery notes. After correcting the recipient, the user manually reset the status and reported a successful recovery send with a new Gmail Message ID; the final post-recovery tracker row was not independently verified. These tests do not establish exactly-once delivery or safe concurrency.

### Verification still required

- Test interrupted executions where Gmail may have accepted the message but the final Sheets update fails.
- Assess overlapping execution behaviour before activation; the read-back is not an atomic lock.
- Independently verify the final tracker row after the ENQ-201 recovery send.
- Test operator alerting and monitoring; the current error branch only updates the tracker.

## 8. Security Considerations

- Do not publish API keys, OAuth tokens or credentials.
- Use synthetic customer information in public examples.
- Review AI-generated content before approving customer communication.
- Keep private workflow credentials outside exported workflow files.
- Sanitise spreadsheet URLs, webhook identifiers, credential references, instance metadata and other private configuration before publishing exports.
- Do not expose personal customer data in screenshots or repository files.
- Keep customer email dispatch subject to explicit human approval.

## 9. Failure Recovery and Duplicate-Dispatch Protection

### Manual recovery procedure

If a record remains in Sending:

1. **Do not automatically retry or reset it.**
2. Inspect the relevant n8n execution and the Gmail Sent folder. Search using the recipient, subject and dispatch attempt timestamp.
3. If the message is confirmed as sent, verify the recipient and content, then manually set Email Sent Status to Sent, record the Gmail Message ID if available, and document the evidence and action in Recovery Notes.
4. If reliable evidence confirms the message was not sent, a reviewer may reset the status to Not Sent after investigation and document the reason in Recovery Notes.
5. If the outcome is uncertain, leave the record in Sending and escalate for manual investigation. Do not risk a duplicate customer email.

The Failed status is for investigation and must not be treated as permission to resend automatically. The error branch is a tracker-state update, not proof that Gmail definitely did not deliver the message.

### Reliability limitations

The status transition and read-back reduce ordinary repeat processing but do not provide exactly-once delivery or an atomic lock. A Gmail send and a Google Sheets update are separate operations and cannot be treated as one transaction.

The system relies on human investigation for interrupted dispatch operations rather than claiming fully automated recovery.

## 10. Next Reliability Milestones

1. Evaluate and mitigate overlapping scheduled executions; do not assume the read-back step is a lock.
2. Run a controlled synthetic dispatch test only after the concurrency approach and test recipient are confirmed.
3. Verify Sent status, Gmail Message ID and dispatch timestamp write-back.
4. Test failure cases and document recovery evidence.
5. Keep Workflow 02 inactive except during explicitly authorised, controlled tests.


### Export audit — 15 December 2026

The supplied n8n exports were inspected: Workflow 01 contains 6 nodes and is marked active; Workflow 02 contains 9 nodes and is marked inactive. The exports contain credential references and a live Google Sheets document identifier, so public copies must remove those bindings and replace the sheet identifier with a setup placeholder. Workflow 01 also contains a hard-coded internal notification recipient, which must be replaced with a user-configured placeholder in the public export.

A discrepancy was identified in the supplied Workflow 02 export: the **Mark Email as Failed** update writes Failed, preserves the dispatch-attempt timestamp and adds recovery notes, but does not explicitly clear the Gmail Message ID. The sanitised portfolio export adds an empty Gmail Message ID mapping to prevent a stale ID being retained. This is a correction to the portable export only; the live n8n workflow has not been changed or re-verified. Apply the same mapping in the live node and export again if the live configuration is intended to match the portfolio copy.
