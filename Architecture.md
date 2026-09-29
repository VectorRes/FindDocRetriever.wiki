# Architecture — FinDoc Retriever

FinDoc Retriever is a RAG (Retrieval-Augmented Generation) system for Excel and PDF documents. It is made up of a React frontend, a FastAPI backend, PostgreSQL + pgvector, swappable embedding providers (OpenAI or a local model), a LangGraph/LangChain answer-generation agent, and — new in this revision — **document version control**, **confidentiality-based access control with audit logging**, and **persistent storage of original files**.

## Architecture diagrams

The architecture is documented in layers, from the big picture down to details. Each diagram answers one question and reads **top to bottom**.

**Legend:** 🆕 new since the previous revision · 🔄 changed since the previous revision. Colors are consistent across diagrams: blue = frontend, green = API, purple = domain services, red = policies, gray = data, orange = external. Dotted arrows = calls to external systems or optional interactions.

### 1. System overview — what are the pieces?

Six layers. A request enters at the top and moves down; policies sit between the services and the data.

```mermaid
flowchart TB
    USER(["👤 Analyst · Reviewer · Admin"])

    subgraph FE["1 · Frontend — React + Vite"]
        direction LR
        CHAT["Chat<br/>cited answers"]
        SRC["Source panel<br/>verify citations"]
        DOCL["Document list 🆕<br/>status · versions"]
    end

    subgraph API["2 · API — FastAPI"]
        direction LR
        RI["/ingest"]
        RQ["/query"]
        RD["/documents"]
    end

    subgraph SVC["3 · Domain services"]
        direction LR
        ING["Ingestion"]
        RET["Retrieval"]
        QA["QA agent<br/>LangGraph"]
        DOCS["Document<br/>management"]
    end

    subgraph POL["4 · Policies 🆕"]
        direction LR
        ACC["Access control<br/>tags · roles"]
        VER["Version control<br/>groups · approval"]
    end

    subgraph DATA["5 · Data"]
        direction LR
        PG[("PostgreSQL<br/>+ pgvector")]
        FILES[("Original files<br/>volume 🆕")]
    end

    subgraph EXT["External"]
        direction TB
        EMB["Embeddings<br/>OpenAI or local"]
        LLM["OpenAI Chat API"]
    end

    USER -->|"HTTP + X-User-Role"| FE
    FE --> API
    API --> SVC
    SVC --> POL
    POL --> DATA
    SVC -.->|"embed · generate"| EXT

    classDef fe fill:#dbeafe,stroke:#1e40af,color:#1e293b
    classDef api fill:#ccfbf1,stroke:#0f766e,color:#1e293b
    classDef svc fill:#ede9fe,stroke:#6d28d9,color:#1e293b
    classDef pol fill:#ffe4e6,stroke:#be123c,color:#1e293b
    classDef data fill:#e2e8f0,stroke:#334155,color:#1e293b
    classDef ext fill:#ffedd5,stroke:#c2410c,color:#1e293b
    class CHAT,SRC,DOCL fe
    class RI,RQ,RD api
    class ING,RET,QA,DOCS svc
    class ACC,VER pol
    class PG,FILES data
    class EMB,LLM ext
```

### 2. Frontend — how the UI is organized

`App.tsx` owns the shared state; everything else is grouped by what the user is doing. All HTTP goes through one client.

```mermaid
flowchart TB
    APP["App.tsx 🔄<br/>role selector · API status · pinned version"]

    subgraph CONV["Conversation"]
        direction LR
        CHAT["Chat.tsx"] --> CIN["ChatInput.tsx"]
        CHAT --> ANS["AnswerMessage.tsx"] --> CIT["CitationBadge.tsx"]
    end

    subgraph SRCG["Source verification"]
        PANEL["SourceVerificationPanel.tsx"]
    end

    subgraph DOCG["Document management 🆕"]
        direction LR
        LIST["DocumentList.tsx<br/>approve · classify · delete · pin"] --> UPL["DocumentUpload.tsx"]
    end

    CLIENT["api/client.ts 🔄<br/>X-User-Role on every call · timeouts · ApiError"]
    BACKEND["Backend REST API"]

    APP --> CONV
    APP --> SRCG
    APP --> DOCG
    CIT -.->|"click citation"| PANEL
    LIST -.->|"ask about this version"| CHAT
    CONV --> CLIENT
    SRCG --> CLIENT
    DOCG --> CLIENT
    CLIENT -->|"HTTP"| BACKEND

    classDef fe fill:#dbeafe,stroke:#1e40af,color:#1e293b
    classDef api fill:#ccfbf1,stroke:#0f766e,color:#1e293b
    class APP,CHAT,CIN,ANS,CIT,PANEL,LIST,UPL,CLIENT fe
    class BACKEND api
```

### 3. Backend — modules by layer

Each request flows top to bottom: **routers → services → policies → data access / providers**. Arrows show the layer-to-layer direction; the table below lists the exact module-to-module calls.

```mermaid
flowchart TB
    subgraph L1["1 · API layer — app/api"]
        direction LR
        RI["routes_ingest.py 🔄"]
        RQ["routes_query.py 🔄"]
        RD["routes_documents.py 🔄"]
    end

    subgraph L2["2 · Domain services"]
        direction LR
        ISVC["ingestion/service.py 🔄"]
        RSVC["retrieval/service.py 🔄"]
        QSVC["qa/service.py 🔄"]
        GRAPH["qa/graph.py"]
        CONV["qa/conversation.py"]
        PARSE["parsers · chunker"]
    end

    subgraph L3["3 · Policies 🆕"]
        direction LR
        ACCESS["retrieval/access.py<br/>tags · roles → permissions"]
        VERS["versioning.py<br/>groups · approval · default version"]
    end

    subgraph L4["4 · Data access"]
        direction LR
        VS["retrieval/vector_store.py 🔄"]
        STORAGE["storage.py"]
        MODELS["db/models.py<br/>Alembic 0001–0012"]
    end

    subgraph L5["5 · Providers"]
        direction LR
        EMBF["embeddings/factory.py"]
        LLMP["qa/llm.py<br/>ChatOpenAI"]
    end

    L1 --> L2
    L2 --> L3
    L3 --> L4
    L2 -.-> L5
    L4 -.-> DB[("PostgreSQL + volume")]

    classDef api fill:#ccfbf1,stroke:#0f766e,color:#1e293b
    classDef svc fill:#ede9fe,stroke:#6d28d9,color:#1e293b
    classDef pol fill:#ffe4e6,stroke:#be123c,color:#1e293b
    classDef data fill:#e2e8f0,stroke:#334155,color:#1e293b
    classDef ext fill:#ffedd5,stroke:#c2410c,color:#1e293b
    class RI,RQ,RD api
    class ISVC,RSVC,QSVC,GRAPH,CONV,PARSE svc
    class ACCESS,VERS pol
    class VS,STORAGE,MODELS,DB data
    class EMBF,LLMP ext
```

Who calls what:

| Caller | Calls |
|---|---|
| `routes_ingest` | `ingestion/service`, `storage` |
| `routes_query` | `retrieval/service`, `qa/service` |
| `routes_documents` | `versioning`, `access`, `storage` |
| `ingestion/service` | parsers + chunker, `versioning`, `access`, `embeddings/factory`, `vector_store` |
| `retrieval/service` | `access`, `embeddings/factory`, `vector_store` |
| `qa/service` | `retrieval/service`, `qa/graph`, `qa/conversation`, `versioning` |
| `qa/graph` | `qa/llm` |
| `vector_store`, `conversation`, `versioning`, `storage` | `db/models` |

### 4. Data model — what is stored?

Grouped by concern: document content, indexing, conversation, and audit.

```mermaid
erDiagram
    DOCUMENT ||--o{ SHEET : "excel"
    SHEET ||--o{ CELL : contains
    DOCUMENT ||--o{ NAMED_RANGE : defines
    DOCUMENT ||--o{ PDF_TABLE : "pdf"
    DOCUMENT ||--o{ PDF_REFERENCE : "pdf notes"
    DOCUMENT ||--o{ CHUNK : "indexed as"
    PDF_TABLE ||--o{ CHUNK : "table rows"
    PDF_REFERENCE ||--o{ CHUNK : "note text"
    DOCUMENT |o--o| DOCUMENT : "superseded_by"
    CONVERSATION_SESSION ||--o{ CONVERSATION_MESSAGE : "turns"

    DOCUMENT {
        uuid id PK
        string filename
        string doc_type "excel | pdf"
        string status "queued/processing/ready/failed"
        string version_group "NEW"
        int version_number "NEW"
        string approval_status "NEW draft | approved"
        bool is_current "default version"
        uuid superseded_by_id FK
        string confidentiality_tag "default restricted"
        text storage_path "original file"
    }
    CHUNK {
        uuid id PK
        uuid document_id FK
        text text
        vector embedding
        int page_number "pdf"
        string sheet_name "excel"
        string cell_range "excel"
        string confidentiality_tag "NEW"
        string extraction_method "native | ocr"
        float confidence
    }
    CONVERSATION_MESSAGE {
        uuid id PK
        uuid session_id FK
        text question
        text answer_text
        json citations
        bool grounded
    }
    RETRIEVAL_AUDIT_LOG {
        uuid id PK
        datetime occurred_at
        string user_id
        json roles
        uuid document_id "no FK"
        uuid chunk_id "no FK"
        string confidentiality_tag
        bool authorized
        text question
    }
```

`RETRIEVAL_AUDIT_LOG` 🆕 has no foreign keys on purpose: the history survives deletion of documents and chunks.

### 5. Deployment — docker-compose

Three containers on top, the volumes each one owns below, and the only external dependency on the right.

```mermaid
flowchart LR
    BROWSER(["Browser"])
    OPENAI["OpenAI API<br/>chat + embeddings"]

    subgraph COMPOSE["docker-compose.yml"]
        direction TB
        FEC["frontend<br/>Vite dev server · :5173"]
        APIC["api<br/>alembic upgrade head + uvicorn · :8000"]
        PGC["postgres<br/>pgvector/pgvector:pg16 · :5432"]
    end

    subgraph VOLS["Named volumes"]
        direction TB
        V1[("postgres_data")]
        V2[("document_storage<br/>/data/documents 🆕")]
        V3[("hf_cache<br/>local embedding model")]
    end

    BROWSER -->|"open UI"| FEC
    BROWSER -->|"REST (CORS)"| APIC
    APIC --> PGC
    PGC --- V1
    APIC --- V2
    APIC --- V3
    APIC -.->|"external"| OPENAI

    classDef fe fill:#dbeafe,stroke:#1e40af,color:#1e293b
    classDef api fill:#ccfbf1,stroke:#0f766e,color:#1e293b
    classDef data fill:#e2e8f0,stroke:#334155,color:#1e293b
    classDef ext fill:#ffedd5,stroke:#c2410c,color:#1e293b
    class FEC fe
    class APIC api
    class PGC,V1,V2,V3 data
    class OPENAI ext
```

## Request flows

### 1. Ingestion and versioning

```mermaid
sequenceDiagram
    autonumber
    participant U as Frontend<br/>(DocumentUpload)
    participant R as routes_ingest
    participant I as ingestion/service
    participant V as versioning
    participant E as Embeddings
    participant D as PostgreSQL
    participant S as storage (volume)

    U->>R: POST /ingest (file, version_of?)
    R->>I: ingest_excel_file / ingest_pdf_file

    rect rgb(237, 233, 254)
        Note over I,D: Register the document
        I->>D: INSERT Document (status=processing, tag=restricted)
        I->>V: assign_version()
        V-->>I: version_group, version_number
    end

    rect rgb(226, 232, 240)
        Note over I,E: Parse and index
        I->>I: parse → chunk
        I->>E: embed(chunks)
        I->>D: INSERT Sheets/Cells or PdfTables/References + Chunks
    end

    I->>V: recompute_group()
    V-->>I: is_current, superseded_by_id
    I-->>R: Document (ready | failed)

    rect rgb(255, 237, 213)
        Note over R,S: Persist original file (even if failed)
        R->>S: save_document_file()
        R->>D: UPDATE storage_path
    end
    R-->>U: DocumentOut
```

### 2. Grounded answer with access control, versioning and audit

```mermaid
sequenceDiagram
    autonumber
    participant U as Frontend (Chat)
    participant Q as routes_query
    participant A as qa/service
    participant R as retrieval/service
    participant P as access.py
    participant V as vector_store
    participant G as LangGraph
    participant D as PostgreSQL

    U->>Q: POST /query/answer<br/>(X-User-Role, X-User-Id, session_id?, document_id?)
    Q->>A: answer_question()
    A->>D: load session history

    rect rgb(255, 228, 230)
        Note over A,D: Retrieve under access control
        A->>R: retrieve()
        R->>P: roles → allowed confidentiality tags
        R->>V: similarity_search(tags, document_id?)
        V->>D: filter is_current + tags, ORDER BY cosine, LIMIT k
        R->>D: INSERT RetrievalAuditLog per chunk
        A->>R: restricted_match_exists()
    end

    rect rgb(237, 233, 254)
        Note over A,G: Generate and ground
        A->>G: invoke(question, chunks, history, restriction_notice)
        G->>G: generate (LLM)
        G->>G: ground_and_validate (drop uncited statements)
    end

    A->>D: describe_versions_used() + record_turn()
    A-->>U: AnswerResponse (statements, citations, versions_used, notice)
```

## Main components

- **Frontend (React + Vite)** — `App.tsx` mounts the chat (`Chat.tsx`, `ChatInput.tsx`, `AnswerMessage.tsx`, `CitationBadge.tsx`), the `SourceVerificationPanel.tsx`, and now the **`DocumentList.tsx`** drawer (with **`DocumentUpload.tsx`**). `DocumentList` shows each document's processing status, detected sheets and version links, and lets the user delete a document, reclassify its confidentiality (UI-gated to `reviewer`, `restricted-reviewer`, `admin`), approve a version (`reviewer`, `financial-controller`, `restricted-reviewer`, `admin`), and **pin the chat to a specific version** (`onAskAboutVersion` → `pinnedDocument` → `document_id` in the query) for audit. `App.tsx` also holds a **role selector** whose value is persisted in `localStorage` and sent as `X-User-Role` by every call; changing role closes the open source panel because it was resolved under the previous role's access. `api/client.ts` centralizes HTTP calls (`getHealth`, `postQueryAnswer`, `uploadDocument`, `listDocuments`, `deleteDocument`, `approveDocument`, `setDocumentConfidentiality`, `resolveDocument`, `getCell`, `documentFileUrl`) with timeout and error handling (`ApiError`). `documentFileUrl` passes the role as `?role=` because iframes and links cannot send custom headers.

- **API (FastAPI)** — `main.py` mounts three routers plus `/health`, with configurable CORS (`cors_allowed_origins`).
  - `routes_ingest.py` — `POST /ingest` accepts `.xlsx`/`.xlsm`/`.pdf` and an optional multipart `version_of` to attach the upload to an existing document's version group. After ingestion it persists the original file and stores `storage_path`.
  - `routes_query.py` — `POST /query`, `POST /query/answer` and `GET /documents/{id}/pdf-structure`. Both query endpoints read `X-User-Role` and `X-User-Id` (used for access filtering and audit) and accept an optional `document_id` to scope the search to a single version.
  - `routes_documents.py` — `GET /documents`, `DELETE /documents/{id}`, `GET /documents/{id}/resolve`, `GET /documents/{id}/cells/{sheet}/{address}`, `GET /documents/{id}/file`, `GET /documents/{id}/versions`, `POST /documents/{id}/approve` (enforced: approver role required, document must be `ready`), `POST /documents/{id}/supersede`, `PATCH /documents/{id}/confidentiality` and `PATCH /documents/{id}/chunks/{chunk_id}/confidentiality`.

- **Access control (`retrieval/access.py`, new)** — Single source of truth for the confidentiality policy. Tags are `public`, `internal`, `restricted` and `restricted:<category>`; anything unlabeled defaults to `restricted`. Roles (`analyst`, `reviewer`, `financial-controller`/`controller`, `restricted-reviewer`, `admin`/`administrator`) map to permissions (`public-access`, `internal-access`, `restricted-access`, `compensation-access`, `related-parties-access`, `legal-access`, …). `X-User-Role` may carry several comma-separated roles or explicit permissions. There is still no real authentication: the header is taken at face value.

- **Version control (`versioning.py`, new)** — Every document belongs to a *version group* derived from the filename (`Budget_v1.xlsx`, `Budget_v2.xlsx` → `excel:budget`; a different period or file type is a different group). Each upload enters as the newest version in `draft` status. The group's **default version** (`is_current=True`) is the latest *approved* version, or the latest ready one if none is approved. Older versions are chained through `superseded_by_id` and remain queryable for audit. `recompute_group()` re-derives all of this after upload, approval, supersede or delete. `APPROVER_ROLES` gates approval.

- **Ingestion** — `ingestion/service.py` orchestrates `excel_parser.py` / `pdf_parser.py` (with OCR fallback) and `chunker.py`. It now also calls `assign_version()` before parsing and `recompute_group()` after (including on failure), and creates every document with the restrictive default tag. `app/storage.py` copies the uploaded file to a persistent directory (`document_storage_dir`) and the path is stored in `Document.storage_path`; `delete_document_file()` cleans it up when a document is deleted. Note that `routes_ingest.py` persists the original bytes **regardless of ingestion outcome** (a `failed` document still keeps its file).

- **Embeddings** — Unchanged: `embeddings/factory.py` selects `openai_provider.py` or `local_provider.py`.

- **Retrieval (changed)** — `retrieval/service.py` now resolves the caller's roles into the set of allowed tags and calls `similarity_search` with `accessible_tags` and `document_id`. In `vector_store.py`, the version scope (`is_current` documents only, or exactly one pinned `document_id`) and the confidentiality filter are applied **before `LIMIT`**, so excluded chunks never consume retrieval slots and never reach the LLM. Every chunk returned is written to `retrieval_audit_logs`, including authorized access to restricted content. `restricted_match_exists()` checks whether the nearest matches include inaccessible tags (their text is never read) so the QA layer can warn the user.

- **QA — answer-generation agent (`app/qa`)** — A **LangGraph** pipeline (`graph.py`: `generate → ground_and_validate → END`) calls an OpenAI chat model via LangChain (`llm.py`, `gpt-4o-mini` by default) with a strict prompt (`prompts.py`) that forces citing only retrieved sources numbered `S1, S2, …`. `ground_and_validate` drops, in code, any statement without a valid citation, and appends a non-cited **restriction notice** when relevant matches were excluded by confidentiality. `conversation.py` persists chat sessions for follow-up context without letting history be a citable source. `service.py` (`answer_question()`) orchestrates retrieval, the restriction check, the graph, and `describe_versions_used()`, which reports for each cited document its version number, approval status, whether it is the current version, and the filename of the current version when a superseded one was used.

- **Database** — PostgreSQL + `pgvector`. `Document` carries versioning (`version_group`, `version_number`, `approval_status`, `approved_at`, `is_current`, `superseded_by_id`), governance (`confidentiality_tag`) and `storage_path`. `Chunk` now has its own `confidentiality_tag`, so sections can be classified independently of their document. New table **`RetrievalAuditLog`** (user, roles, action, document/chunk ids, tag, authorized flag, question, timestamp) intentionally stores ids **without foreign keys** so audit history survives deletion of the source content. Alembic migrations now run from **0001 to 0012**:

  | Migration | Purpose |
  |---|---|
  | 0001–0003 | Initial schema, drop ivfflat index, OpenAI embedding dimensions |
  | 0004–0006 | PDF support, PDF structured data (tables/references), chunk OCR confidence |
  | 0007 | Conversation sessions and messages |
  | 0008 | `is_current`, `superseded_by_id`, initial `confidentiality_tag` |
  | 0009 | `storage_path` |
  | 0010 🆕 | Restrictive confidentiality default, 64-char tags, chunk-level `confidentiality_tag` |
  | 0011 🆕 | `retrieval_audit_logs` |
  | 0012 🆕 | `version_group`, `version_number`, `approval_status`, `approved_at` (existing docs backfilled as `approved`) |

- **Infrastructure** — `docker-compose.yml` defines three services: `postgres` (`pgvector/pgvector:pg16`), `api` (`alembic upgrade head` + uvicorn, with the `document_storage:/data/documents` volume and `hf_cache`), and `frontend` (Vite dev server, configurable via `FRONTEND_PORT`/`VITE_API_URL`). Named volumes: `postgres_data`, `hf_cache`, `document_storage`.