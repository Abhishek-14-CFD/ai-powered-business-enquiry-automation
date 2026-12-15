# Nexora Industrial GmbH — Workflow Architecture

**Nexora Industrial GmbH is a fictional portfolio demonstration brand, positioned as premium industrial technology.** The proposed tagline is “Engineering Tomorrow's Industry.” Brand palette: navy `#14283F`, slate `#24445D`, teal `#38B9C8`, light grey `#E8EEF2` and white `#FFFFFF`. The connected Gmail account is a personal test account, not an official Nexora business mailbox.

## Project Overview

The Nexora Industrial GmbH — AI-Powered Business Enquiry Automation system consists of two connected n8n workflows.

- **Workflow 01:** Captures incoming business enquiries, analyses them using Google Gemini, generates structured information and stores the results in Google Sheets before sending an internal Gmail notification.
- **Workflow 02:** Retrieves human-approved enquiries, claims one eligible record for dispatch, verifies the claim by reading the tracker again, sends the customer email through Gmail and updates the record. Gmail success and error outputs are handled separately.

## Workflow 01 — Nexora Business Enquiry Intake and AI Classification

### Objective

Automate the collection, classification and initial processing of incoming business enquiries.

### Architecture

The Gemini Chat Model and Structured Output Parser are supporting subnodes connected to the corresponding inputs of the Basic LLM Chain. They are not sequential downstream steps.

~~~mermaid
flowchart LR
    A["Enquiry Form"] --> B["Basic LLM Chain"]
    M["Gemini Chat Model"] -. "Model input" .-> B
    P["Structured Output Parser"] -. "Output parser input" .-> B
    B --> C["Append row in Google Sheets"]
    C --> D["Internal Gmail notification"]
~~~

### Current Limitation

AI processing occurs before the enquiry is appended to Google Sheets. If the AI chain or parser fails, the raw enquiry may not reach the tracker. Persisting the raw submission before AI processing is a planned reliability improvement.

## Workflow 02 — Nexora Customer Enquiry Approval & Email Dispatch

### Objective

Automate customer email dispatch while retaining human control over outgoing communication.

### Current architecture

~~~mermaid
flowchart TD
    A["Schedule Trigger — every minute"] --> B["Get first row: Approved AND Not Sent"]
    B --> C{"Approved AND Not Sent?"}
    C -->|True| D["Update by Enquiry ID: Sending + timestamp"]
    D --> E["Read back same Enquiry ID: Sending"]
    E --> F{"Read-back status = Sending?"}
    F -->|True| G["Gmail: send customer email"]
    G -->|Success| H["Mark Email as Sent: Sent + Gmail Message ID"]
    G -->|Error| K["Mark Email as Failed: Failed + recovery note"]
    C -->|False| I["No dispatch in this execution"]
    F -->|False| J["No Gmail dispatch"]
~~~

Both Get Row(s) nodes are configured to return only the first matching row. This limits each retrieval to one item, but it does not prevent two overlapping executions from retrieving the same record before either marks it Sending.

The read-back check verifies the stored Sending status before Gmail. It is not an atomic lock or a guarantee against concurrent execution races.

### Workflow Components

| Component | Responsibility |
|---|---|
| Schedule Trigger | Runs every minute when the workflow is active. |
| Initial Get Row(s) | Filters for Approved AND Not Sent and returns only the first matching row. |
| IF | Rechecks both approval and email status conditions. |
| First Update Row | Matches by Enquiry ID; writes Sending and the dispatch attempt timestamp. |
| Read-back Get Row(s) | Filters by the same Enquiry ID and Sending status; returns the first matching row. |
| IF1 | Allows Gmail only when the read-back status is Sending. |
| Gmail Send Message | Sends the original enquiry's draft to its customer email address. Retry On Fail is disabled; On Error uses Continue (using error output). |
| Mark Email as Sent | Success output only. Matches by Enquiry ID; writes Sent and the Gmail Message ID returned by Gmail. |
| Mark Email as Failed | Error output only. Matches by Enquiry ID; writes Failed, preserves the dispatch-attempt timestamp and records recovery guidance. The supplied live export does not explicitly clear Gmail Message ID; the sanitised public export adds an empty mapping as a documented portability correction. |

### Status Lifecycles

**Approval Status**

| Status | Description |
|---|---|
| Pending | Awaiting human review. |
| Approved | Marked as approved by a human reviewer. |
| Rejected | Not approved for dispatch. |

**Email Sent Status**

| Status | Description |
|---|---|
| Not Sent | Not yet dispatched. |
| Sending | Dispatch attempt has started. |
| Sent | Gmail send operation returned successfully and the tracker update completed. |
| Failed | Requires investigation; it does not trigger an automatic retry. |

## Google Sheets — Enquiry Tracker

The live tracker has **23 columns (A–W)**. The dispatch and recovery fields at the end are:

| Column | Field | Purpose |
|---|---|---|
| T | Dispatch Attempted At | Dispatch attempt timestamp. |
| U | Gmail Message ID | Gmail message identifier returned after a successful send. |
| V | Recovery Notes | Manual investigation and recovery record. |
| W | Enquiry ID | Per-enquiry identifier used for matching updates and read-back. |

The Email Sent Status dropdown contains Not Sent, Sending, Sent and Failed.

## Reliability, Testing and Limitations

### Implemented safeguards

- Initial retrieval filters Approved AND Not Sent.
- Initial retrieval returns only the first matching row.
- IF rechecks the approval and email status conditions.
- The first update matches by Enquiry ID and writes Sending plus a timestamp.
- A read-back checks the same Enquiry ID and Sending status.
- IF1 routes only its True branch to Gmail.
- Gmail automatic retry is disabled; the error output routes to Mark Email as Failed.
- The final update matches by Enquiry ID and is configured to write Sent and the Gmail Message ID.
- Workflow 02 is currently inactive. Keep it inactive except during explicitly authorised, controlled tests.

### Test evidence — 14–15 December 2026

- **ENQ-192:** One explicitly approved synthetic enquiry was dispatched to a developer-controlled test mailbox. The n8n execution succeeded, the email was received, and the tracker showed Sent with a dispatch timestamp and Gmail Message ID.
- **Queue and rejection test:** ENQ-200 and ENQ-201 were approved test records and the queue test showed both reaching Sent. ENQ-198 remained Rejected / Not Sent and was excluded. This demonstrates the tested queue behaviour, not a guarantee of sequential or race-free processing.
- **Gmail failure test:** ENQ-201 was deliberately given a blank recipient. Gmail returned an invalid-email error; the error output ran Mark Email as Failed and the tracker showed Failed with recovery notes.
- **Manual recovery:** The recipient was corrected, the user manually reset Failed to Not Sent, and reported that the recovery execution succeeded and generated a new Gmail Message ID. The final post-recovery tracker state was not independently verified from a screenshot.

Workflow 02 was deactivated after controlled tests. No claim of exactly-once delivery or concurrency safety is made.

### Important limitations

- The read-back is not an atomic lock. Overlapping scheduled executions can still race before the Sending update becomes visible.
- One-row retrieval does not prevent overlapping runs.
- A record can remain Sending after an interrupted execution or a failure before/after Gmail.
- Gmail may accept a message even if the final Sheets update fails; the tracker can then remain Sending without a stored Message ID.
- Exactly-once email delivery is not guaranteed.
- One successful synthetic single-record test on 14 December 2026 verified the Sent status, Gmail Message ID and dispatch timestamp write-back. Additional cases remain untested.
- Gmail errors are routed to a dedicated Mark Email as Failed tracker-update branch. This is not a customer-facing or operator alert.

### Manual Recovery

If a record remains in Sending:

1. Do not automatically retry or reset it.
2. Inspect the n8n execution and Gmail Sent folder using recipient, subject and dispatch attempt timestamp.
3. If sent is confirmed, manually set the tracker to Sent, record the Gmail Message ID if available, and document the evidence in Recovery Notes.
4. If reliable evidence confirms no email was sent, a reviewer may reset the status to Not Sent after investigation and document the reason.
5. If the outcome is uncertain, leave the status as Sending and investigate; do not risk a duplicate.

The Failed status is for investigation, not an automatic resend instruction. Recovery requires a human to inspect the Gmail outcome, correct the underlying issue and deliberately reset the status when safe.

## Security Considerations

- API keys and OAuth credentials must remain private.
- Public examples should use synthetic customer information.
- AI-generated drafts should be reviewed before approval.
- Customer email dispatch requires human approval.
- Private credential references, webhook identifiers, spreadsheet URLs and instance metadata must be removed or sanitised before publishing workflow exports.
- Public repository screenshots should not expose personal information.

## Planned Improvements

- Implement and test a concurrency safeguard stronger than a read-back check.
- Perform controlled synthetic dispatch and failure tests.
- Verify final Gmail Message ID, Sent status and timestamp write-back.
- Persist the raw enquiry before AI processing.
- Strengthen approval audit controls and record-change checks.
- Add explicit error monitoring and recovery notifications.
- Add reproducible setup instructions and a synthetic test suite.
- Build an enquiry performance dashboard.


### Export audit — 15 December 2026

The supplied n8n exports were inspected: Workflow 01 contains 6 nodes and is marked active; Workflow 02 contains 9 nodes and is marked inactive. The exports contain credential references and a live Google Sheets document identifier, so public copies must remove those bindings and replace the sheet identifier with a setup placeholder. Workflow 01 also contains a hard-coded internal notification recipient, which must be replaced with a user-configured placeholder in the public export.

A discrepancy was identified in the supplied Workflow 02 export: the **Mark Email as Failed** update writes Failed, preserves the dispatch-attempt timestamp and adds recovery notes, but does not explicitly clear the Gmail Message ID. The sanitised portfolio export adds an empty Gmail Message ID mapping to prevent a stale ID being retained. This is a correction to the portable export only; the live n8n workflow has not been changed or re-verified. Apply the same mapping in the live node and export again if the live configuration is intended to match the portfolio copy.
