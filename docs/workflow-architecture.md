
# Workflow Architecture

## Workflow 01 — Enquiry Intake and AI Classification

```mermaid
flowchart LR
    A["Customer Form"] --> B["Basic LLM Chain"]
    B --> C["Google Gemini"]
    C --> D["Output Parser"]
    D --> E["Google Sheets"]
    E --> F["Internal Gmail Alert"]
```

## Workflow 02 — Human Approval and Email Dispatch

```mermaid
flowchart LR
    A["Schedule Trigger"] --> B["Read Google Sheets"]
    B --> C{"Approved AND Not Sent?"}
    C -->|Yes| D["Set Status: Sending"]
    D --> E["Send Customer Email"]
    E --> F["Set Status: Sent"]
    C -->|No| G["Wait for Next Check"]
```

## Technology Stack

- **Automation:** n8n
- **AI:** Google Gemini
- **Structured output:** n8n Structured Output Parser
- **Data storage and approval:** Google Sheets
- **Email communication:** Gmail
- **Version control:** GitHub
