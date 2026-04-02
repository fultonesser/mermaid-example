# Risk Benefit Assessment (RBA) Workflow Architecture

This document outlines the front-end compliance and approval workflow for the custom RBA system.

```mermaid
flowchart TD
    %% Styling
    classDef form fill:#4F46E5,stroke:#312E81,stroke-width:2px,color:#fff;
    classDef logic fill:#F59E0B,stroke:#B45309,stroke-width:2px,color:#fff;
    classDef database fill:#10B981,stroke:#047857,stroke-width:2px,color:#fff;
    classDef user fill:#3B82F6,stroke:#1D4ED8,stroke-width:2px,color:#fff;

    subgraph Phase 1: Master Creation & Approval
        A([Staff Submits Master RBA Form]):::form --> B{Manager Reviews<br/>via Front-End Inbox}:::logic
        B -- Rejected --> C[Return to Staff for Edits]:::user
        C --> B
        B -- Approved --> D[(Advanced Post Creation:<br/>Publish Live RBA CPT)]:::database
    end

    subgraph Phase 2: The Dashboard 'Pull' Engine
        D --> E([Staff Logs into Dashboard]):::user
        E --> F[Staff Sets 'Working in Today' Location]:::user
        F --> G{Background Query:<br/>Any unsigned RBAs<br/>for this location?}:::logic
        G -- None --> H[Dashboard: All Clear]:::database
        G -- Found --> I[Dashboard Widget:<br/>'Action Required: Sign RBA']:::logic
    end

    subgraph Phase 3: Sign-Off & Amendments
        I --> J([Staff Submits Sign-Off Form]):::form
        J --> K{Location Amendment<br/>Added?}:::logic
        K -- No --> L[(Database: Marked Compliant)]:::database
        K -- Yes --> M{Manager Reviews<br/>Amendment}:::logic
        M -- Approved --> L
        M -- Rejected --> I
    end

    subgraph Phase 4: Revisions & Updates
        L -.-> N([Staff or Manager Edits Master RBA]):::form
        N --> O{Manager Approves<br/>New Version?}:::logic
        O -- No --> N
        O -- Yes --> P[(Update CPT & Reset Signatures)]:::database
        P --> Q[Email Alert Sent:<br/>'Please Re-Sign Updated RBA']:::logic
        Q -.-> E
    end
```
