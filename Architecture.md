# Architecture — FinDoc Retriever

FinDoc Retriever is an assistant for financial documents. It reads Excel workbooks and PDFs, answers questions about them with a citation for every figure, compares figures across documents and calculates financial ratios — and each user only sees the documents their role allows.

## Architecture diagram

```mermaid
flowchart LR
    USER(["User"])

    subgraph SYSTEM["FinDoc Retriever"]
        direction LR
        FE["Frontend<br/>React"]

        subgraph BACKEND["Backend"]
            direction LR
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
        direction TB
        LLM["OpenAI<br/>LLM · embeddings"]
        MON["Langfuse<br/>monitoring"]
        REPO["SharePoint ·<br/>Google Drive"]
    end

    USER --> FE
    FE --> ROUTER
    BACKEND --> DB
    ING & RET & QA & ANA -.-> LLM
    QA & ANA & SYNC -.-> MON
    SYNC -.->|"reads files"| REPO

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

The solid box is FinDoc Retriever itself; every backend component uses the database. The dashed box holds the **external systems**, which are not part of FinDoc Retriever; each dotted arrow shows which component uses which one:

- **OpenAI** — Ingestion and Retrieval (embeddings for search), QA agent (drafting answers) and Financial analysis (finding figures in documents).
- **Langfuse** — receives a trace of each answer, calculation and sync from the QA agent, Financial analysis and Repository sync.
- **SharePoint · Google Drive** — only Repository sync reads files from them.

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

## How the QA agent works

```mermaid
flowchart TB
    Q(["User question"])

    subgraph AGENT["QA agent"]
        direction TB
        R["1 · Retrieve<br/>find the relevant passages<br/>the user is allowed to see"]
        F{"Any relevant<br/>passages?"}
        T["2 · Triage (AI)<br/>is the answer in the passages?<br/>for which company and period?"]
        D{"Is the question<br/>ambiguous?"}
        C["Ask for clarification<br/>which company or period?"]
        G["3 · Generate (AI)<br/>draft the answer from the passages,<br/>citing each one"]
        V["4 · Verify<br/>remove statements without a source<br/>and figures not in their source"]
        S{"Anything<br/>reliable left?"}
        A["Answer<br/>with citations, confidence<br/>and warnings"]
        N["No reliable answer<br/>+ suggested team to consult"]
    end

    Q --> R --> F
    F -->|"no: unrelated to<br/>the documents"| N
    F -->|"yes"| T --> D
    D -->|"yes"| C
    D -->|"no"| G --> V --> S
    S -->|"yes"| A
    S -->|"no: not in<br/>the documents"| N

    classDef step fill:#ede9fe,stroke:#6d28d9,color:#1e293b
    classDef llm fill:#ffedd5,stroke:#c2410c,color:#1e293b
    classDef out fill:#dcfce7,stroke:#15803d,color:#1e293b
    classDef warn fill:#fef9c3,stroke:#a16207,color:#1e293b
    class R,V step
    class T,G llm
    class A out
    class C,N warn
    style AGENT fill:#faf5ff,stroke:#6d28d9
```

Orange steps, marked **(AI)**, use the AI model (OpenAI); purple steps are done by FinDoc's own code. The AI only reads and writes text: **which documents it may see and whether its answer holds up are decided in code.**

1. **Retrieve** — finds the passages most relevant to the question, in English or Spanish, only among the documents the user's role allows, with the company the question names first. Passages below a minimum relevance are discarded.
2. **Triage** — the AI reports whether the passages contain what was asked and for which companies and periods. If the question could mean several (e.g. revenue of two companies, or of two years), the agent **asks which one** instead of guessing.
3. **Generate** — the AI drafts the answer using only those passages, citing the passage behind each statement.
4. **Verify** — the code removes any statement without a valid citation and any figure that doesn't appear in its cited source, flags sources that disagree, and rates the answer's confidence (high, medium, low).

**Questions the documents can't answer** end in "No reliable answer", by one of two paths:

- **Unrelated to the documents** (e.g. "What's the weather tomorrow?"): no passage is relevant enough, so the agent stops right after Retrieve — the AI is not even called.
- **On topic but not in the documents** (e.g. a company or a year that was never uploaded): the AI finds nothing that supports an answer, or Verify removes everything it drafted.

In both cases the agent says so — it never shows an unverified figure — and suggests the team to consult (Accounting, Tax, Treasury, FP&A…). If the answer exists only in documents the user's role can't see, the agent also says that some information was restricted and left out.

Otherwise the user gets the answer with clickable citations to the exact page or cell, plus any warnings: draft or lower-ranked source, restricted information left out, low confidence.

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
| QA agent | `backend/app/qa/` (the agent itself is a LangGraph graph in `graph.py`) |
| Financial analysis | `backend/app/figures/`, `backend/app/ratios/`, `backend/app/dashboard/` |
| Repository sync | `backend/app/sync/` |
| Database | `backend/app/db/` (models and migrations) |

Everything runs with `docker compose up` (frontend, backend, database and, optionally, Langfuse); setup details are in the README.