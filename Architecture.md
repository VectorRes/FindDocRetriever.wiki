## Architecture diagram

```mermaid
flowchart TB
    USER(["User"])

    subgraph SYSTEM["FinDoc Retriever"]
        direction TB
        FE["Frontend<br/>React"]

        subgraph BACKEND["Backend"]
            direction TB
            ROUTER["API router<br/>FastAPI"]
            ING["Ingestion"]
            RET["Retrieval"]
            QA["QA agent"]
            ANA["Financial analysis"]
            SYNC["Repository sync"]
            ROUTER --> ING & RET & QA & ANA & SYNC
        end

        DB[("Database<br/>PostgreSQL + pgvector")]
    end

    subgraph EXTERNAL["External systems — outside FinDoc Retriever, called by the backend"]
        direction TB
        LLM["OpenAI — AI model<br/>used by Ingestion, Retrieval,<br/>QA agent, Financial analysis"]
        REPO["SharePoint · Google Drive<br/>used by Repository sync"]
        MON["Langfuse — monitoring<br/>used by QA agent, Financial<br/>analysis, Repository sync"]
    end

    USER --> FE
    FE --> ROUTER
    ING & RET & QA & ANA & SYNC --> DB

    classDef fe fill:#dbeafe,stroke:#1e40af,color:#1e293b
    classDef api fill:#ccfbf1,stroke:#0f766e,color:#1e293b
    classDef svc fill:#ede9fe,stroke:#6d28d9,color:#1e293b
    classDef data fill:#e2e8f0,stroke:#334155,color:#1e293b
    classDef ext fill:#ffedd5,stroke:#c2410c,color:#1e293b
    class FE fe
    class ROUTER api
    class ING,RET,QA,ANA,SYNC svc
    class DB data
    class LLM,REPO,MON ext
    style SYSTEM fill:#ffffff,stroke:#334155,stroke-width:2px
    style BACKEND fill:#faf5ff,stroke:#6d28d9
    style EXTERNAL fill:#fff7ed,stroke:#c2410c,stroke-width:2px,stroke-dasharray:6 4
```

The solid box is FinDoc Retriever itself; every backend component uses the database. The dashed box holds the **external systems**: they are not part of FinDoc Retriever, and each one names the backend components that call it (there is no single line, because no single component calls them all).