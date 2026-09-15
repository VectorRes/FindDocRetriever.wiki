# Architecture — FinDoc Retriever

FinDoc Retriever is a RAG (Retrieval-Augmented Generation) system for Excel and PDF documents, made up of a React frontend, a FastAPI backend, PostgreSQL + pgvector, swappable embedding providers (OpenAI or a local model), and a LangGraph/LangChain-based answer-generation agent.

## Architecture diagram

```mermaid
flowchart TB
    %% ===== FRONTEND =====
    subgraph FE["Frontend — React + Vite"]
        FEAPP["App.tsx"]
        FECHAT["Chat.tsx / ChatInput.tsx<br/>AnswerMessage.tsx / CitationBadge.tsx"]
        FEPANEL["SourceVerificationPanel.tsx"]
        FECLIENT["api/client.ts"]
    end

    %% ===== API =====
    subgraph API["API — FastAPI (main.py)"]
        RI["routes_ingest.py<br/>POST /ingest"]
        RQ["routes_query.py<br/>POST /query<br/>POST /query/answer 🆕<br/>GET /documents/{id}/pdf-structure"]
        RD["routes_documents.py 🆕<br/>resolve · cells · file<br/>supersede · confidentiality"]
        HEALTH["GET /health"]
    end

    %% ===== INGESTION =====
    subgraph ING["Ingestion"]
        ISVC["service.py"]
        PARSE["excel_parser.py / pdf_parser.py"]
        CHK["chunker.py"]
        STORAGE["storage.py 🆕<br/>persists the original file"]
    end

    %% ===== EMBEDDINGS =====
    subgraph EMB["Embeddings"]
        FACT["factory.py"]
        OAI["openai_provider.py"]
        LOC["local_provider.py"]
    end

    %% ===== RETRIEVAL =====
    subgraph RET["Retrieval"]
        RSVC["service.py · retrieve()"]
        VS["vector_store.py<br/>similarity_search"]
    end

    %% ===== QA AGENT =====
    subgraph QA["QA agent 🆕 — LangGraph + LangChain"]
        QSVC["service.py<br/>answer_question()"]
        CONV["conversation.py<br/>sessions and turns"]
        GRAPH["graph.py<br/>generate → ground_and_validate"]
        LLM["llm.py<br/>ChatOpenAI"]
    end

    %% ===== DATABASE =====
    subgraph DB["PostgreSQL + pgvector"]
        DOCT[("Document<br/>+ versioning / confidentiality")]
        CHUNK[("Chunk")]
        CONVDB[("ConversationSession /<br/>ConversationMessage 🆕")]
        OTHERDB[("Sheet · Cell · NamedRange<br/>PdfTable · PdfReference")]
    end

    %% ===== INFRA =====
    subgraph INFRA["docker-compose.yml"]
        FEC["frontend 🆕"]
        APIC["api"]
        PGC["postgres"]
    end

    %% ---- flow ----
    FEAPP --> FECHAT --> FECLIENT
    FEAPP --> FEPANEL --> FECLIENT
    FECLIENT -->|"POST /query/answer"| RQ
    FECLIENT -->|"resolve / cells / file"| RD
    FECLIENT -->|"GET /health"| HEALTH

    RI --> ISVC --> PARSE --> CHK --> FACT
    FACT --> OAI
    FACT --> LOC
    FACT --> VS
    ISVC --> STORAGE
    STORAGE --> DOCT
    RD --> STORAGE
    ISVC --> DOCT

    RQ -->|"/query"| RSVC
    RQ -->|"/query/answer"| QSVC
    RSVC --> FACT
    RSVC --> VS
    VS --> CHUNK

    QSVC --> CONV --> CONVDB
    QSVC --> RSVC
    QSVC --> GRAPH --> LLM
    LLM -.->|"external API"| OPENAICHAT["OpenAI Chat API"]

    DOCT --- OTHERDB
    APIC --> PGC
    APIC --- DOCT

    style FE fill:#1e293b,color:#fff
    style API fill:#0f766e,color:#fff
    style ING fill:#7c3aed,color:#fff
    style EMB fill:#b45309,color:#fff
    style RET fill:#0369a1,color:#fff
    style QA fill:#9d174d,color:#fff
    style DB fill:#334155,color:#fff
    style INFRA fill:#475569,color:#fff
```

## Main components

- **Frontend (React + Vite)** — New. `App.tsx` mounts the chat (`Chat.tsx`, `ChatInput.tsx`, `AnswerMessage.tsx`, `CitationBadge.tsx`) and the `SourceVerificationPanel.tsx`, which shows the source cell/page when a citation is clicked. `api/client.ts` centralizes HTTP calls (`getHealth`, `postQueryAnswer`, `resolveDocument`, `getCell`, `documentFileUrl`), with timeout and error handling (`ApiError`).
- **API (FastAPI)** — `main.py` now mounts three routers: `routes_ingest.py` (`POST /ingest`), `routes_query.py` (`POST /query`, **new `POST /query/answer`**, `GET /documents/{id}/pdf-structure`), and **`routes_documents.py`, new**, with endpoints for document resolution (`GET /documents/{id}/resolve`), cell lookup (`GET /documents/{id}/cells/{sheet}/{address}`), downloading the original file (`GET /documents/{id}/file`), versioning (`POST /documents/{id}/supersede`), and confidentiality (`PATCH /documents/{id}/confidentiality`, gated by the `X-User-Role` header). Configurable CORS middleware was also added (`cors_allowed_origins`).
- **Ingestion** — No structural changes: `ingestion/service.py` orchestrates `excel_parser.py` / `pdf_parser.py` (with OCR fallback) and `chunker.py`. `app/storage.py` was added; it copies the uploaded file to a persistent directory (`document_storage_dir`) **after** ingestion succeeds, and stores the path in `Document.storage_path` so it can later be served from `routes_documents.py`.
- **Embeddings** — Unchanged: `embeddings/factory.py` selects `openai_provider.py` or `local_provider.py`.
- **Retrieval** — Unchanged: `retrieval/service.py` + `vector_store.py` (cosine similarity search).
- **QA — answer-generation agent (new `app/qa` module)** — Implements a **LangGraph** pipeline (`graph.py`: `generate → ground_and_validate → END`) that calls an OpenAI chat model via LangChain (`llm.py`, `gpt-4o-mini` by default) using a strict prompt (`prompts.py`) that forces citing only retrieved sources, numbered as `S1, S2, ...`. `ground_and_validate` drops, in code, any statement that lacks a valid citation to a real retrieved source. `conversation.py` persists chat sessions (`ConversationSession`/`ConversationMessage`) to give context to follow-up questions, without letting the history itself be used as a citable source. `service.py` (`answer_question()`) orchestrates everything: retrieves context via `retrieval.service.retrieve()`, invokes the graph, and records the turn.
- **Database** — PostgreSQL + `pgvector`. Added the `ConversationSession` and `ConversationMessage` models, and `Document` gained versioning/governance columns: `is_current`, `superseded_by_id`, `confidentiality_tag`, and `storage_path`. Alembic migrations now run from 0001 to 0009 (covering PDF support, structured data, OCR confidence, conversation sessions, and storage path).
- **Infrastructure** — `docker-compose.yml` now defines **three** services: `postgres` (`pgvector/pgvector:pg16`), `api` (uvicorn + `alembic upgrade head`, with the new `document_storage:/data/documents` volume), and **`frontend`, new** (Vite dev server, configurable via `FRONTEND_PORT`/`VITE_API_URL`).