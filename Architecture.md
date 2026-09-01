# Architecture — FinDoc Retriever

FinDoc Retriever is a RAG (Retrieval-Augmented Generation) system for Excel and PDF documents, built with FastAPI, PostgreSQL + pgvector, and swappable embedding providers (OpenAI or a local model).

## Architecture diagram

```mermaid
flowchart TB
    subgraph CLIENT["Client"]
        USER["User / HTTP client"]
    end

    subgraph API["FastAPI (backend/app/main.py)"]
        direction TB
        HEALTH["GET /health"]

        subgraph ROUTES["app/api"]
            RI["routes_ingest.py<br/>POST /ingest"]
            RQ["routes_query.py<br/>POST /query<br/>GET /documents/{id}/pdf-structure"]
        end
    end

    subgraph INGESTION["app/ingestion"]
        direction TB
        ISVC["service.py<br/>ingest_excel_file / ingest_pdf_file"]
        EXP["excel_parser.py"]
        PDP["pdf_parser.py<br/>(native text + OCR fallback)"]
        CHK["chunker.py<br/>chunk_workbook / chunk_pdf"]
    end

    subgraph EMBEDDINGS["app/embeddings"]
        direction TB
        FACT["factory.py<br/>get_embedding_provider()"]
        OAI["openai_provider.py<br/>(text-embedding-3-small)"]
        LOC["local_provider.py<br/>(BAAI/bge-m3)"]
    end

    subgraph RETRIEVAL["app/retrieval"]
        direction TB
        RSVC["service.py<br/>retrieve()"]
        VS["vector_store.py<br/>add_chunks / similarity_search"]
    end

    subgraph DB["app/db — PostgreSQL + pgvector"]
        direction TB
        MODELS["models.py"]
        DOCT[("Document")]
        SHEET[("Sheet / Cell / NamedRange")]
        CHUNK[("Chunk (embedding vector)")]
        PTAB[("PdfTable")]
        PREF[("PdfReference")]
        MIG["migrations (Alembic)"]
    end

    subgraph INFRA["Infrastructure (docker-compose.yml)"]
        direction TB
        APIC["api container<br/>(uvicorn + alembic upgrade)"]
        PGC["postgres container<br/>(pgvector/pgvector:pg16)"]
    end

    USER -->|"uploads .xlsx/.xlsm/.pdf file"| RI
    USER -->|"asks a question in natural language"| RQ
    USER --> HEALTH

    RI --> ISVC
    ISVC -->|"Excel file"| EXP
    ISVC -->|"PDF file"| PDP
    EXP --> CHK
    PDP --> CHK
    CHK -->|"text chunks"| FACT
    FACT --> OAI
    FACT --> LOC
    FACT -->|"embeddings"| VS
    ISVC -->|"persists document, sheets/cells,<br/>PDF tables and references"| MODELS

    RQ --> RSVC
    RSVC --> FACT
    RSVC --> VS
    VS -->|"similarity_search<br/>(cosine distance)"| CHUNK

    MODELS --- DOCT
    MODELS --- SHEET
    MODELS --- CHUNK
    MODELS --- PTAB
    MODELS --- PREF
    MIG -.->|"alembic upgrade head"| MODELS

    APIC -->|"SQLAlchemy / psycopg"| PGC
    PGC --- DOCT
    PGC --- CHUNK

    OAI -.->|"external API"| OPENAI["OpenAI API"]

    style CLIENT fill:#1e293b,color:#fff
    style API fill:#0f766e,color:#fff
    style INGESTION fill:#7c3aed,color:#fff
    style EMBEDDINGS fill:#b45309,color:#fff
    style RETRIEVAL fill:#0369a1,color:#fff
    style DB fill:#334155,color:#fff
    style INFRA fill:#475569,color:#fff
```

## Main components

- **API (FastAPI)** — `main.py` mounts the routes from `routes_ingest.py` (`POST /ingest`) and `routes_query.py` (`POST /query`, `GET /documents/{id}/pdf-structure`), plus the `GET /health` endpoint.
- **Ingestion** — `ingestion/service.py` orchestrates parsing: `excel_parser.py` for spreadsheets or `pdf_parser.py` for PDFs (native text extraction with OCR fallback). The result is passed through `chunker.py` to split the content before generating embeddings.
- **Embeddings** — `embeddings/factory.py` selects the provider based on configuration: `openai_provider.py` (`text-embedding-3-small` model) or `local_provider.py` (`BAAI/bge-m3` model).
- **Retrieval** — `retrieval/service.py` embeds the user's question and uses `vector_store.py` to run a similarity search (cosine distance) over the `Chunk` table.
- **Database** — PostgreSQL with the `pgvector` extension. Key models in `db/models.py`: `Document`, `Sheet`/`Cell`/`NamedRange`, `Chunk` (holding the embedding vector), `PdfTable`, and `PdfReference`. Migrations are managed with Alembic.
- **Infrastructure** — `docker-compose.yml` defines two services: `api` (uvicorn + `alembic upgrade head` on startup) and `postgres` (`pgvector/pgvector:pg16` image).