# Architecture — FinDoc Retriever

FinDoc Retriever es un sistema RAG (Retrieval-Augmented Generation) para documentos Excel y PDF, compuesto por un frontend en React, un backend FastAPI, PostgreSQL + pgvector, proveedores de embeddings intercambiables (OpenAI o un modelo local) y un agente de generación de respuestas basado en LangGraph/LangChain.

## Diagrama de arquitectura

```mermaid
flowchart TB
    subgraph CLIENT["Frontend (React + Vite, frontend/src)"]
        direction TB
        APP["App.tsx"]
        CHAT["Chat.tsx / ChatInput.tsx<br/>AnswerMessage.tsx / CitationBadge.tsx"]
        PANEL["SourceVerificationPanel.tsx"]
        APICLIENT["api/client.ts<br/>getHealth, postQueryAnswer,<br/>resolveDocument, getCell, documentFileUrl"]
    end

    subgraph API["FastAPI (backend/app/main.py)"]
        direction TB
        HEALTH["GET /health"]

        subgraph ROUTES["app/api"]
            RI["routes_ingest.py<br/>POST /ingest"]
            RQ["routes_query.py<br/>POST /query<br/>POST /query/answer<br/>GET /documents/{id}/pdf-structure"]
            RD["routes_documents.py<br/>GET /documents/{id}/resolve<br/>GET /documents/{id}/cells/{sheet}/{addr}<br/>GET /documents/{id}/file<br/>POST /documents/{id}/supersede<br/>PATCH /documents/{id}/confidentiality"]
        end
    end

    subgraph INGESTION["app/ingestion"]
        direction TB
        ISVC["service.py<br/>ingest_excel_file / ingest_pdf_file"]
        EXP["excel_parser.py"]
        PDP["pdf_parser.py<br/>(native text + OCR fallback, confianza OCR)"]
        CHK["chunker.py<br/>chunk_workbook / chunk_pdf"]
    end

    STORAGE["app/storage.py<br/>save_document_file / get_document_file_path<br/>(persiste el archivo original en disco)"]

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

    subgraph QA["app/qa — agente de respuestas (LangGraph + LangChain)"]
        direction TB
        QSVC["service.py<br/>answer_question()"]
        CONV["conversation.py<br/>sesiones y turnos previos<br/>(ConversationSession/Message)"]
        GRAPH["graph.py<br/>generate → ground_and_validate → END"]
        LLM["llm.py<br/>ChatOpenAI (gpt-4o-mini)"]
        PROMPTS["prompts.py<br/>system prompt + etiquetado de fuentes (S1, S2...)"]
        QASCHEMAS["schemas.py<br/>LLM* (contrato del modelo) →<br/>Resolved*/Grounded* (citas verificadas)"]
    end

    subgraph DB["app/db — PostgreSQL + pgvector"]
        direction TB
        MODELS["models.py"]
        DOCT[("Document<br/>+ is_current / superseded_by_id<br/>+ confidentiality_tag / storage_path")]
        SHEET[("Sheet / Cell / NamedRange")]
        CHUNK[("Chunk (embedding vector,<br/>extraction_method, confidence)")]
        PTAB[("PdfTable")]
        PREF[("PdfReference")]
        CSESS[("ConversationSession")]
        CMSG[("ConversationMessage")]
        MIG["migraciones (Alembic, 0001–0009)"]
    end

    subgraph INFRA["Infraestructura (docker-compose.yml)"]
        direction TB
        FEC["frontend container<br/>(vite dev server)"]
        APIC["api container<br/>(uvicorn + alembic upgrade)"]
        PGC["postgres container<br/>(pgvector/pgvector:pg16)"]
        VOL["volumen document_storage<br/>(/data/documents)"]
    end

    APP --> CHAT
    APP --> PANEL
    CHAT --> APICLIENT
    PANEL --> APICLIENT
    APICLIENT -->|"POST /query/answer"| RQ
    APICLIENT -->|"GET /health"| HEALTH
    APICLIENT -->|"resolve / cells / file"| RD

    RI --> ISVC
    ISVC -->|"archivo Excel"| EXP
    ISVC -->|"archivo PDF"| PDP
    EXP --> CHK
    PDP --> CHK
    CHK -->|"chunks de texto"| FACT
    FACT --> OAI
    FACT --> LOC
    FACT -->|"embeddings"| VS
    ISVC -->|"persiste document, sheets/cells,<br/>tablas y referencias del PDF"| MODELS
    RI -->|"tras ingestión exitosa"| STORAGE
    STORAGE -->|"guarda storage_path"| DOCT
    RD -->|"sirve el archivo original"| STORAGE

    RQ -->|"/query"| RSVC
    RQ -->|"/query/answer"| QSVC
    RSVC --> FACT
    RSVC --> VS
    VS -->|"similarity_search<br/>(cosine distance)"| CHUNK

    QSVC --> CONV
    QSVC --> RSVC
    QSVC --> GRAPH
    CONV --> CSESS
    CONV --> CMSG
    GRAPH --> LLM
    GRAPH --> PROMPTS
    GRAPH --> QASCHEMAS
    LLM -.->|"API externa"| OPENAICHAT["OpenAI Chat API"]

    MODELS --- DOCT
    MODELS --- SHEET
    MODELS --- CHUNK
    MODELS --- PTAB
    MODELS --- PREF
    MODELS --- CSESS
    MODELS --- CMSG
    MIG -.->|"alembic upgrade head"| MODELS

    APIC -->|"SQLAlchemy / psycopg"| PGC
    APIC --- VOL
    PGC --- DOCT
    PGC --- CHUNK

    OAI -.->|"API externa"| OPENAI["OpenAI Embeddings API"]

    style CLIENT fill:#1e293b,color:#fff
    style API fill:#0f766e,color:#fff
    style INGESTION fill:#7c3aed,color:#fff
    style EMBEDDINGS fill:#b45309,color:#fff
    style RETRIEVAL fill:#0369a1,color:#fff
    style QA fill:#9d174d,color:#fff
    style DB fill:#334155,color:#fff
    style INFRA fill:#475569,color:#fff
```

## Componentes principales

- **Frontend (React + Vite)** — Nuevo. `App.tsx` monta el chat (`Chat.tsx`, `ChatInput.tsx`, `AnswerMessage.tsx`, `CitationBadge.tsx`) y el `SourceVerificationPanel.tsx`, que muestra la celda/página fuente al hacer clic en una cita. `api/client.ts` centraliza las llamadas HTTP (`getHealth`, `postQueryAnswer`, `resolveDocument`, `getCell`, `documentFileUrl`), con manejo de timeouts y errores (`ApiError`).
- **API (FastAPI)** — `main.py` ahora monta tres routers: `routes_ingest.py` (`POST /ingest`), `routes_query.py` (`POST /query`, **`POST /query/answer`** nuevo, `GET /documents/{id}/pdf-structure`) y **`routes_documents.py`, nuevo**, con endpoints de resolución de documentos (`GET /documents/{id}/resolve`), lectura de celdas (`GET /documents/{id}/cells/{sheet}/{address}`), descarga del archivo original (`GET /documents/{id}/file`), versionado (`POST /documents/{id}/supersede`) y confidencialidad (`PATCH /documents/{id}/confidentiality`, controlado por el header `X-User-Role`). También se añadió middleware CORS configurable (`cors_allowed_origins`).
- **Ingestión** — Sin cambios estructurales: `ingestion/service.py` orquesta `excel_parser.py` / `pdf_parser.py` (con fallback OCR) y `chunker.py`. Se añadió `app/storage.py`, que copia el archivo subido a un directorio persistente (`document_storage_dir`) **después** de que la ingestión tiene éxito, y guarda la ruta en `Document.storage_path` para servirlo luego desde `routes_documents.py`.
- **Embeddings** — Sin cambios: `embeddings/factory.py` selecciona `openai_provider.py` o `local_provider.py`.
- **Retrieval** — Sin cambios: `retrieval/service.py` + `vector_store.py` (búsqueda por similitud coseno).
- **QA — agente de generación de respuestas (nuevo módulo `app/qa`)** — Implementa un pipeline **LangGraph** (`graph.py`: `generate → ground_and_validate → END`) que llama a un modelo de chat de OpenAI vía LangChain (`llm.py`, `gpt-4o-mini` por defecto) usando un prompt estricto (`prompts.py`) que obliga a citar únicamente fuentes recuperadas, numeradas como `S1, S2, ...`. `ground_and_validate` descarta en código cualquier afirmación sin cita válida a una fuente real. `conversation.py` persiste sesiones de chat (`ConversationSession`/`ConversationMessage`) para dar contexto a preguntas de seguimiento, sin permitir que el historial se use como fuente citable. `service.py` (`answer_question()`) orquesta todo: recupera contexto vía `retrieval.service.retrieve()`, invoca el grafo y guarda el turno.
- **Base de datos** — PostgreSQL + `pgvector`. Se agregaron los modelos `ConversationSession` y `ConversationMessage`, y `Document` ganó columnas de versionado/gobierno: `is_current`, `superseded_by_id`, `confidentiality_tag` y `storage_path`. Migraciones Alembic ahora van de 0001 a 0009 (incluyen soporte PDF, datos estructurados, confianza OCR, sesiones de conversación y storage path).
- **Infraestructura** — `docker-compose.yml` ahora define **tres** servicios: `postgres` (`pgvector/pgvector:pg16`), `api` (uvicorn + `alembic upgrade head`, con el nuevo volumen `document_storage:/data/documents`) y **`frontend`, nuevo** (servidor de desarrollo Vite, puerto configurable vía `FRONTEND_PORT`/`VITE_API_URL`).