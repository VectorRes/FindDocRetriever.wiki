# Architecture — FinDoc Retriever

FinDoc Retriever is an assistant for financial documents. It reads Excel workbooks and PDFs, answers questions about them with a citation for every figure, compares figures across documents and calculates financial ratios — and each user only sees the documents their role allows.

## Architecture diagram

```mermaid
flowchart TB
    USER(["👤 User"])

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

    subgraph EXTERNAL["External systems — outside FinDoc Retriever"]
        direction LR
        LLM["OpenAI<br/>LLM · embeddings"]
        REPO["SharePoint ·<br/>Google Drive"]
        MON["Langfuse<br/>monitoring"]
    end

    USER --> FE
    FE --> ROUTER
    ING & RET & QA & ANA & SYNC --> DB
    BACKEND -.->|"calls"| EXTERNAL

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

The solid box is FinDoc Retriever itself. Everything in the dashed box is an **external system** the backend calls; it is not part of FinDoc Retriever.

## Components

| Component | What it does |
|---|---|
| **Frontend** (React) | The web application users work in. |
| **API router** (FastAPI) | Single entry point of the backend: receives every request from the frontend and routes it to the right component. |
| **Ingestion** | Reads uploaded Excel and PDF files, splits them into searchable pieces with their page or cell, and keeps the original file. |
| **Retrieval** | Finds the pieces of the documents most relevant to a question, among those the user is allowed to see, with the company the question names first. |
| **QA agent** | Writes the answer from the retrieved pieces only, with a citation for every statement; checks every figure against its source, rates its confidence and asks for clarification when the question is ambiguous. |
| **Financial analysis** | Compares one figure across documents and calculates financial ratios and their trend over time; the arithmetic is done in code, not by the AI, and every input is cited. |
| **Repository sync** | Keeps connected SharePoint and Google Drive folders in sync: new and edited files are ingested, permission changes and deletions are reflected, and failed files are retried. |
| **Database** (PostgreSQL + pgvector) | Stores documents and their versions, the searchable index, conversations, calculated ratios and the audit log. |

## External systems

| System | Used for |
|---|---|
| **OpenAI** | The language model that drafts answers and extracts figures, and the embeddings used to search. |
| **SharePoint · Google Drive** | The company's document repositories, connected by signing in with a Microsoft or Google account. |
| **Langfuse** | Monitoring: records each step of every answer so wrong or slow answers can be investigated. |

## How a question is answered

1. The user asks a question in the frontend.
2. The API router passes it to the QA agent.
3. Retrieval finds the relevant pieces the user is allowed to see.
4. The QA agent asks OpenAI to draft an answer from those pieces only, then verifies every statement and figure against its source.
5. The user gets the answer with citations to the exact page or cell, plus any warnings (draft or lower-ranked source, restricted information, low confidence).

## Built-in safeguards

- **Access by role:** every document has a confidentiality level; users only see what their role allows, and every access is recorded in an audit log.
- **Approved versions:** answers use the latest approved version of each document and say which one they used.
- **Trusted sources first:** ERP/EPM data ranks above official reports, and those above internal reports; answers warn when a draft or lower-ranked source was used.
- **Repository permissions:** access changes and deletions in SharePoint or Google Drive are applied on the next sync.

## Where it lives in the code

| Component | Location |
|---|---|
| Frontend | `frontend/` |
| API router | `backend/app/main.py`, `backend/app/api/` |
| Ingestion | `backend/app/ingestion/` |
| Retrieval | `backend/app/retrieval/` |
| QA agent | `backend/app/qa/` |
| Financial analysis | `backend/app/figures/`, `backend/app/ratios/`, `backend/app/dashboard/` |
| Repository sync | `backend/app/sync/` |
| Database | `backend/app/db/` (models and migrations) |

Everything runs with `docker compose up` (frontend, backend, database and, optionally, Langfuse); setup details are in the README.