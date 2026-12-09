
# Workflow Architecture

## Workflow 01 — Enquiry Intake and AI Classification

```mermaid
flowchart TD
    A[Customer submits enquiry form] --> B[Basic LLM Chain]
    B --> C[Google Gemini]
    C --> D[Structured Output Parser]
    D --> E[Google Sheets: Store enquiry]
    E --> F[Gmail: Internal notification]
```

## Workflow 02 — Human Approval and Email Dispatch

```mermaid
flowchart TD
    A[Schedule Trigger: Every minute] --> B[Read Google Sheets]
    B --> C{Approved and Not Sent?}
    C -- Yes --> D[Update status: Sending]
    D --> E[Gmail: Send customer email]
    E --> F[Update status: Sent]
    C -- No --> G[Wait for next check]
```

## Technology Stack

- **Automation:** n8n
- **AI:** Google Gemini
- **Structured output:** n8n Structured Output Parser
- **Data storage and approval:** Google Sheets
- **Email communication:** Gmail
- **Version control and documentation:** GitHub
