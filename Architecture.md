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
            ALL["all backend components"]
            ROUTER --> ING & RET & QA & ANA & SYNC
            ING & RET & QA & ANA & SYNC ~~~ ALL
        end

        DB[("Database<br/>PostgreSQL + pgvector")]
    end

    subgraph EXTERNAL["External systems — outside FinDoc Retriever"]
        direction LR
        LLM["OpenAI<br/>AI model"]
        REPO["SharePoint ·<br/>Google Drive"]
        MON["Langfuse<br/>monitoring"]
    end

    USER --> FE
    FE --> ROUTER
    ALL --> DB
    ALL -.-> EXTERNAL

    classDef fe fill:#dbeafe,stroke:#1e40af,color:#1e293b
    classDef api fill:#ccfbf1,stroke:#0f766e,color:#1e293b
    classDef svc fill:#ede9fe,stroke:#6d28d9,color:#1e293b
    classDef band fill:#ddd6fe,stroke:#6d28d9,stroke-dasharray:3 3,color:#4c1d95
    classDef data fill:#e2e8f0,stroke:#334155,color:#1e293b
    classDef ext fill:#ffedd5,stroke:#c2410c,color:#1e293b
    class FE fe
    class ROUTER api
    class ING,RET,QA,ANA,SYNC svc
    class ALL band
    class DB data
    class LLM,REPO,MON ext
    style SYSTEM fill:#ffffff,stroke:#334155,stroke-width:2px
    style BACKEND fill:#faf5ff,stroke:#6d28d9
    style EXTERNAL fill:#fff7ed,stroke:#c2410c,stroke-width:2px,stroke-dasharray:6 4
```

The solid box is FinDoc Retriever itself. The arrows leaving "all backend components" mean the backend's components, together, use the database and call the external systems in the dashed box, which are not part of FinDoc Retriever. Which component uses which external system is listed in the table below.