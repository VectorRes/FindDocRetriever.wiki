# Architecture — FinDoc Retriever

FinDoc Retriever is a RAG (Retrieval-Augmented Generation) system for Excel and PDF financial documents. It is made up of a React frontend, a FastAPI backend, PostgreSQL + pgvector, swappable embedding providers (OpenAI or a local model) and a LangGraph/LangChain answer-generation agent, on top of document version control, confidentiality-based access control with audit logging, and persistent storage of original files.

New in this revision: **relevance-scored, bilingual retrieval** with a lexical search for statement rows, a **QA pipeline with triage, clarification, confidence scoring and escalation**, **cross-document comparison** with Excel export, and a **financial ratio engine** with cited inputs.

## Architecture diagrams

The architecture is documented in layers, from the big picture down to details. Each diagram answers one question and reads **top to bottom**.

**Legend:** 🆕 new since the previous revision · 🔄 changed since the previous revision. Colors are consistent across diagrams: blue = frontend, green = API, purple = domain services, red = policies, gray = data, orange = external. Dotted arrows = calls to external systems or optional interactions.

### 1. System overview — what are the pieces?

Six layers. A request enters at the top and moves down; policies sit between the services and the data.

```mermaid
flowchart TB
    USER(["👤 Analyst · Reviewer · Controller · Admin"])

    subgraph FE["1 · Frontend — React + Vite"]
        direction LR
        CHAT["Chat<br/>cited answers"]
        CMP["Compare 🆕<br/>one metric across documents"]
        RAT["Ratios 🆕<br/>liquidity · solvency · profitability · efficiency"]
        SRC["Source panel<br/>verify citations"]
        DOCL["Document list<br/>status · versions"]
    end

    subgraph API["2 · API — FastAPI"]
        direction LR
        RI["/ingest"]
        RQ["/query"]
        RD["/documents"]
        RC["/compare 🆕"]
        RR["/ratios 🆕"]
    end

    subgraph SVC["3 · Domain services"]
        direction LR
        ING["Ingestion"]
        RET["Retrieval 🔄"]
        QA["QA agent 🔄<br/>LangGraph"]
        FIG["Figure extraction 🆕<br/>comparison"]
        RATIO["Ratio engine 🆕"]
        DOCS["Document<br/>management"]
    end

    subgraph POL["4 · Policies"]
        direction LR
        ACC["Access control<br/>tags · roles"]
        VER["Version control<br/>groups · approval"]
    end

    subgraph DATA["5 · Data"]
        direction LR
        PG[("PostgreSQL<br/>+ pgvector")]
        FILES[("Original files<br/>volume")]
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
    SVC -.->|"embed · triage · generate · extract · translate"| EXT

    classDef fe fill:#dbeafe,stroke:#1e40af,color:#1e293b
    classDef api fill:#ccfbf1,stroke:#0f766e,color:#1e293b
    classDef svc fill:#ede9fe,stroke:#6d28d9,color:#1e293b
    classDef pol fill:#ffe4e6,stroke:#be123c,color:#1e293b
    classDef data fill:#e2e8f0,stroke:#334155,color:#1e293b
    classDef ext fill:#ffedd5,stroke:#c2410c,color:#1e293b
    class CHAT,CMP,RAT,SRC,DOCL fe
    class RI,RQ,RD,RC,RR api
    class ING,RET,QA,FIG,RATIO,DOCS svc
    class ACC,VER pol
    class PG,FILES data
    class EMB,LLM ext
```

### 2. Frontend — how the UI is organized

`App.tsx` owns the shared state and switches between three views (Chat, Compare, Ratios); everything else is grouped by what the user is doing. All HTTP goes through one client.

```mermaid
flowchart TB
    APP["App.tsx 🔄<br/>view switch · role selector · API status · pinned version"]

    subgraph CONV["Conversation"]
        direction LR
        CHAT["Chat.tsx"] --> CIN["ChatInput.tsx"]
        CHAT --> ANS["AnswerMessage.tsx 🔄<br/>confidence · clarification · escalation · conflicts"] --> CIT["CitationBadge.tsx"]
    end

    subgraph ANALYSIS["Analysis 🆕"]
        direction LR
        CMPV["ComparisonView.tsx<br/>metric · period · Excel export"]
        RATV["RatiosView.tsx<br/>categories · period · review held ratios"]
    end

    subgraph SRCG["Source verification"]
        PANEL["SourceVerificationPanel.tsx"]
    end

    subgraph DOCG["Document management"]
        direction LR
        LIST["DocumentList.tsx<br/>approve · classify · delete · pin"] --> UPL["DocumentUpload.tsx"]
    end

    CLIENT["api/client.ts 🔄<br/>X-User-Role on every call · timeouts · ApiError"]
    BACKEND["Backend REST API"]

    APP --> CONV
    APP --> ANALYSIS
    APP --> SRCG
    APP --> DOCG
    CIT -.->|"click citation"| PANEL
    CMPV -.->|"click citation"| PANEL
    RATV -.->|"click citation"| PANEL
    LIST -.->|"ask about this version"| CHAT
    CONV --> CLIENT
    ANALYSIS --> CLIENT
    SRCG --> CLIENT
    DOCG --> CLIENT
    CLIENT -->|"HTTP"| BACKEND

    classDef fe fill:#dbeafe,stroke:#1e40af,color:#1e293b
    classDef api fill:#ccfbf1,stroke:#0f766e,color:#1e293b
    class APP,CHAT,CIN,ANS,CIT,CMPV,RATV,PANEL,LIST,UPL,CLIENT fe
    class BACKEND api
```

### 3. Backend — modules by layer

Each request flows top to bottom: **routers → services → policies → data access / providers**. Arrows show the layer-to-layer direction; the table below lists the exact module-to-module calls.

```mermaid
flowchart TB
    subgraph L1["1 · API layer — app/api"]
        direction LR
        RI["routes_ingest.py"]
        RQ["routes_query.py 🔄"]
        RD["routes_documents.py"]
        RC["routes_compare.py 🆕"]
        RR["routes_ratios.py 🆕"]
    end

    subgraph L2["2 · Domain services"]
        direction LR
        ISVC["ingestion/service.py"]
        PARSE["parsers · chunker 🔄"]
        RSVC["retrieval/service.py 🔄"]
        QSVC["qa/service.py 🔄"]
        QEXP["qa/query_expansion.py 🆕"]
        SROWS["qa/statement_rows.py 🆕"]
        GRAPH["qa/graph.py 🔄"]
        QCONF["qa/confidence.py 🆕"]
        FORM["qa/formula_context.py 🆕"]
        CONV["qa/conversation.py"]
        FEXT["figures/extraction.py 🆕"]
        FCMP["figures/comparison.py · export.py 🆕"]
        RENG["ratios/engine.py · formulas.py · mapping.py 🆕"]
        ESC["escalation.py 🆕"]
    end

    subgraph L3["3 · Policies"]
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
    class RI,RQ,RD,RC,RR api
    class ISVC,PARSE,RSVC,QSVC,QEXP,SROWS,GRAPH,QCONF,FORM,CONV,FEXT,FCMP,RENG,ESC svc
    class ACCESS,VERS pol
    class VS,STORAGE,MODELS,DB data
    class EMBF,LLMP ext
```

Who calls what:

| Caller | Calls |
|---|---|
| `routes_ingest` | `ingestion/service`, `storage` |
| `routes_query` | `retrieval/service` (`/query`), `qa/service` (`/query/answer`) |
| `routes_documents` | `versioning`, `access`, `storage` |
| `routes_compare` 🆕 | `figures/comparison`, `figures/export` |
| `routes_ratios` 🆕 | `ratios/engine` |
| `ingestion/service` | parsers + chunker, `versioning`, `access`, `embeddings/factory`, `vector_store` |
| `retrieval/service` | `access`, `embeddings/factory`, `vector_store` |
| `qa/service` | `qa/query_expansion`, `qa/statement_rows`, `qa/formula_context`, `retrieval/service` (restriction check), `qa/graph`, `qa/conversation`, `versioning` |
| `qa/query_expansion` | `retrieval/service`, `qa/llm` (translation) |
| `qa/statement_rows` | `figures/extraction` (row labels, access-checked sources), `ratios/mapping` (label normalization) |
| `qa/graph` | `qa/llm`, `qa/confidence`, `escalation` |
| `figures/comparison` | `figures/extraction`, `escalation` |
| `figures/extraction` | `retrieval/service`, `access`, `qa/llm`, `qa/confidence` (figure verification) |
| `ratios/engine` | `figures/extraction`, `ratios/formulas`, `ratios/mapping` |
| `vector_store`, `conversation`, `versioning`, `storage` | `db/models` |

### 4. Data model — what is stored?

Grouped by concern: document content, indexing, conversation, and audit. Comparison and ratios are computed on request and store nothing beyond the retrieval audit entries their lookups write.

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
        string version_group
        int version_number
        string approval_status "draft | approved"
        bool is_current "default version"
        uuid superseded_by_id FK
        string confidentiality_tag "default restricted"
        text storage_path "original file"
    }
    CHUNK {
        uuid id PK
        uuid document_id FK
        text text "PDF rows: title, row label, period-labelled values"
        vector embedding
        string content_type "text | table_row | reference"
        int page_number "pdf"
        string sheet_name "excel"
        string cell_range "excel"
        string confidentiality_tag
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

`RETRIEVAL_AUDIT_LOG` has no foreign keys on purpose: the history survives deletion of documents and chunks.

PDF table rows 🔄 are indexed as one chunk per row, with each value labelled by its column, e.g. `Financial table page 50 (CONSOLIDATED BALANCE SHEETS (in millions)), row 'Total assets': 2024=624,894; 2025=818,042`. Figure extraction and the chat's statement-row search depend on those labels.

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
        V2[("document_storage<br/>/data/documents")]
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
        I->>I: parse (native text, OCR fallback, tables) → chunk (one chunk per labelled table row)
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

### 2. Grounded answer with access control, versioning and audit 🔄

```mermaid
sequenceDiagram
    autonumber
    participant U as Frontend (Chat)
    participant Q as routes_query
    participant A as qa/service
    participant X as query_expansion
    participant R as retrieval/service
    participant T as statement_rows
    participant G as LangGraph
    participant D as PostgreSQL

    U->>Q: POST /query/answer<br/>(X-User-Role, X-User-Id, session_id?, document_id?)
    Q->>A: answer_question()
    A->>D: load session history, resolve a clarification reply

    rect rgb(255, 228, 230)
        Note over A,D: Retrieve under access control
        A->>X: retrieve_with_translation()
        X->>X: translate the question (English ↔ Spanish)
        X->>R: retrieve() for each language
        R->>D: filter is_current + allowed tags + score ≥ RETRIEVAL_MIN_SCORE, ORDER BY cosine, LIMIT k
        R->>D: INSERT RetrievalAuditLog per chunk
        X-->>A: interleaved, max 60 % per document
        A->>T: statement_rows(question, translation)
        T->>D: table rows whose label the question names (same documents, access-checked, audited)
        A->>R: restricted_match_exists() (relevant matches only)
    end

    rect rgb(237, 233, 254)
        Note over A,G: Triage, generate and ground
        A->>G: invoke(question, chunks, history, restriction_notice, statement_rows)
        G->>G: triage (LLM): metric in sources? entities / periods? judgment?
        alt ambiguous (several entities or periods)
            G-->>A: needs_clarification + options
        else answer
            G->>G: generate (LLM, cites S1…Sn)
            G->>G: ground_and_validate: drop uncited statements and unverifiable figures,<br/>conflicts (same line only), check against the statement row,<br/>confidence + escalation
        end
    end

    A->>A: explain_formulas() ("how is X calculated?")
    A->>D: describe_versions_used() + record_turn()
    A-->>U: AnswerResponse (statements, citations, confidence, escalation, versions_used, notice)
```

### 3. Comparison and ratios 🆕

```mermaid
sequenceDiagram
    autonumber
    participant U as Frontend (Compare / Ratios)
    participant API as routes_compare / routes_ratios
    participant ENG as comparison / ratios/engine
    participant F as figures/extraction
    participant R as retrieval/service
    participant L as OpenAI Chat
    participant D as PostgreSQL

    U->>API: POST /compare (document_ids, metric, period?)<br/>or POST /ratios (document_ids, period?, categories?)
    API->>ENG: compare_documents() / calculate_ratios()
    loop each document × each metric / line item (ratios: in parallel)
        ENG->>F: extract_figure(document, metric, period, labels?)
        F->>D: statement rows labelled with the item's standard names (ratios)
        F->>R: retrieve(document_id, min_score=0)
        F->>L: which source states it, value as written, period, entity
        F->>F: verify the value is in the source · choose the column from the row's labels ·<br/>scale stated by the source · re-cite the labelled row
        F-->>ENG: ExtractedFigure (value, citation, period, coverage, issues)
    end
    ENG->>ENG: deterministic arithmetic (no model):<br/>variances / reconciliation, or ratio formulas + derivations,<br/>periods · companies · currencies · plausibility checks
    ENG-->>API: ComparisonOut / RatioReportOut (status calculated | needs_review | unavailable)
    API-->>U: values with citations (comparison also as .xlsx via /compare/export.xlsx)
```

## Main components

- **Frontend (React + Vite)** — `App.tsx` switches between three views: **Chat** (`Chat.tsx`, `ChatInput.tsx`, `AnswerMessage.tsx`, `CitationBadge.tsx`), **Compare** (`ComparisonView.tsx`) 🆕 and **Ratios** (`RatiosView.tsx`) 🆕. Citations from any view open the `SourceVerificationPanel.tsx`. `AnswerMessage` shows the answer's confidence level and reasons, conflicting values, clarification options (clicking one sends it as the reply), the suggested escalation team and a banner when a non-current version was used. `ComparisonView` compares one metric across the selected documents, highlights values that don't reconcile with the baseline and exports the table to Excel. `RatiosView` calculates ratios by category and period, shows each ratio's formula and cited inputs, and holds `needs_review` ratios until the analyst confirms them ("I've reviewed it — show ratio").
  The **`DocumentList.tsx`** drawer (with **`DocumentUpload.tsx`**) shows each document's processing status, detected sheets and version links. From it the user can:
  - delete a document;
  - reclassify its confidentiality (UI-gated to `reviewer`, `restricted-reviewer`, `admin`);
  - approve a version (`reviewer`, `financial-controller`, `restricted-reviewer`, `admin`);
  - **pin the chat to a specific version** (`onAskAboutVersion` → `pinnedDocument` → `document_id` in the query), for audit.

  `App.tsx` also holds a **role selector**, persisted in `localStorage` and sent as `X-User-Role` by every call. Changing role closes the open source panel, because it was resolved under the previous role's access. `api/client.ts` centralizes HTTP calls (`getHealth`, `postQueryAnswer`, `uploadDocument`, `listDocuments`, `deleteDocument`, `approveDocument`, `setDocumentConfidentiality`, `resolveDocument`, `getCell`, `documentFileUrl`, `compareDocuments` 🆕, `exportComparison` 🆕, `calculateRatios` 🆕) with timeout and error handling (`ApiError`). `documentFileUrl` passes the role as `?role=`, because iframes and links cannot send custom headers.

- **API (FastAPI)** — `main.py` mounts five routers plus `/health`, with configurable CORS (`cors_allowed_origins`).
  - `routes_ingest.py` — `POST /ingest` accepts `.xlsx`/`.xlsm`/`.pdf` and an optional multipart `version_of` to attach the upload to an existing document's version group. After ingestion it persists the original file and stores `storage_path`.
  - `routes_query.py` 🔄 — `POST /query` (ranked chunks, each with its relevance `score`; `[]` when nothing is relevant), `POST /query/answer` and `GET /documents/{id}/pdf-structure`. Both query endpoints read `X-User-Role` and `X-User-Id` (access filtering and audit) and accept an optional `document_id` to scope the search to one version.
  - `routes_documents.py` — `GET /documents`, `DELETE /documents/{id}`, `GET /documents/{id}/resolve`, `GET /documents/{id}/cells/{sheet}/{address}`, `GET /documents/{id}/file`, `GET /documents/{id}/versions`, `POST /documents/{id}/approve` (enforced: approver role required, document must be `ready`), `POST /documents/{id}/supersede`, `PATCH /documents/{id}/confidentiality` and `PATCH /documents/{id}/chunks/{chunk_id}/confidentiality`.
  - `routes_compare.py` 🆕 — `POST /compare` (`document_ids` with the baseline first, `metric`, optional `period`) and `POST /compare/export.xlsx`, which exports the comparison shown on screen (posted back, not recomputed) with its citations.
  - `routes_ratios.py` 🆕 — `GET /ratios/definitions` (the formula library) and `POST /ratios` (`document_ids`, optional `period`, `ratios`, `categories`). Returns **503** when the model service fails for every input.

- **Access control (`retrieval/access.py`)** — Single source of truth for the confidentiality policy.
  - **Tags:** `public`, `internal`, `restricted` and `restricted:<category>`; anything unlabeled defaults to `restricted`.
  - **Roles → permissions:** roles (`analyst`, `reviewer`, `financial-controller`/`controller`, `restricted-reviewer`, `admin`/`administrator`) map to permissions (`public-access`, `internal-access`, `restricted-access`, `compensation-access`, `related-parties-access`, `legal-access`, …).
  - **Header:** `X-User-Role` may carry several comma-separated roles or explicit permissions. There is still no real authentication: the header is taken at face value.
  - **Scope:** figure extraction checks access per document, and statement-row lookups are access-checked and audited like retrieval.

- **Version control (`versioning.py`)**
  - **Groups:** every document belongs to a *version group* derived from the filename (`Budget_v1.xlsx`, `Budget_v2.xlsx` → `excel:budget`). A different period or file type is a different group.
  - **New uploads:** each upload enters as the newest version, in `draft` status.
  - **Default version:** the group's default (`is_current=True`) is the latest *approved* version, or the latest ready one if none is approved.
  - **History:** older versions are chained through `superseded_by_id` and remain queryable for audit.
  - **Upkeep:** `recompute_group()` re-derives all of this after upload, approval, supersede or delete. `APPROVER_ROLES` gates approval.

- **Ingestion** 🔄 — `ingestion/service.py` orchestrates `excel_parser.py` / `pdf_parser.py` (native text, OCR fallback, table detection) and `chunker.py`. It calls `assign_version()` before parsing and `recompute_group()` after (including on failure), and creates every document with the restrictive default tag.
  - **Excel:** the chunker detects the real header row, so a row reads `Utilidad neta: 2024=610000` with its sheet title, currency and formula.
  - **PDF:** the chunker turns each table row into a chunk with every value labelled by its column. Column headings come from:
    - point-in-time dates (`As of …`, `Al 31 de diciembre de …`);
    - numeric dates (`31/12/2024`);
    - runs of years and period groups (`Three Months Ended`, `Year To Date`, `Tres meses terminados`);
    - change columns (`Variación absoluta`).
  - **PDF repairs:**
    - drops note-reference columns;
    - joins numbers split across cells or by spaces;
    - restores figures glued to the row label after `$` and lost closing parentheses;
    - reattaches minus signs printed in their own cell;
    - re-reads letter-spaced labels as printed.
  - **Original files:** `app/storage.py` copies the uploaded file to `document_storage_dir`, and `routes_ingest.py` persists it **regardless of ingestion outcome**.

- **Embeddings** — `embeddings/factory.py` selects `openai_provider.py` (`text-embedding-3-small` by default) or `local_provider.py` (`BAAI/bge-m3`).

- **Retrieval** 🔄 — `retrieval/service.py` resolves the caller's roles into allowed tags and calls `similarity_search` with `accessible_tags`, `document_id` and a relevance floor.
  - **Order of filters:** in `vector_store.py`, the version scope (current documents, or one pinned `document_id`), the confidentiality filter and the relevance floor (`RETRIEVAL_MIN_SCORE`, cosine similarity, default 0.25) are all applied **before `LIMIT`**. Excluded or irrelevant chunks never consume retrieval slots and never reach the LLM.
  - **Ranking:** each `RetrievedChunk` carries its `score`. When nothing is relevant the result is empty.
  - **Audit:** every chunk returned is written to `retrieval_audit_logs`, including authorized access to restricted content.
  - **Restriction check:** `restricted_match_exists()` checks whether *relevant* matches include inaccessible tags (their text is never read), so the QA layer can warn the user.
  - **Figure extraction:** passes `min_score=0`, because there the document is already chosen.

- **QA — answer-generation agent (`app/qa`)** 🔄
  - **Retrieval for questions (`query_expansion.py`, `statement_rows.py`):**
    - each question is also searched in the other language (English ↔ Spanish, decided from the question's words; `QUERY_TRANSLATION`);
    - results are interleaved, and with no version pinned one document takes at most 60 % of the sources;
    - `statement_rows.py` adds a lexical search next to the similarity search: the table rows whose label the question (or its translation) names, from the documents already retrieved, go first, so in a long filing a note's "Total" or a letter's rounded figure can't outrank the statement line itself (`Total activo`).
    - `formula_context.py` adds the cells a retrieved Excel formula references, and `explain_formulas()` spells out "how is X calculated?" answers from the workbook.
  - **Pipeline (`graph.py`):** a **LangGraph** pipeline `triage → (clarify | generate → ground_and_validate) → END`, calling an OpenAI chat model via LangChain (`llm.py`, `gpt-4o-mini` by default).
    - `triage` reports facts per source: whether the figure is there, for which entities and periods, and whether the question needs a professional judgment.
    - **The code**, not the model, decides ambiguity: a figure present for several entities or periods the question doesn't specify returns `needs_clarification` with options taken from the sources, and the reply is resolved against the original question.
    - `generate` uses a strict prompt (`prompts.py`): cite only `S1, S2, …`; prefer statement rows over notes and exact table figures over rounded text; use the column for the period and span asked; never turn a percentage into an amount; never give another line item as the one asked for.
  - **Grounding (`ground_and_validate`, in code):**
    - drops statements without a valid citation;
    - drops statements whose figures aren't in their cited sources (`confidence.py`: tolerant of rounding and number formats; a percentage only supports a percentage);
    - flags conflicts only between values of the **same line** (same label, in two documents or the same table);
    - lowers confidence when the statement row named by the question reports different figures than the answer;
    - appends a non-cited **restriction notice** when relevant matches were excluded.
  - **Confidence and escalation:**
    - `confidence.py` scores each answer (`high`/`medium`/`low`, with reasons) from dropped statements, unverified figures, the model's self-assessment, judgment questions, conflicts and the relevance of the cited sources;
    - `escalation.py` suggests the owning team (Accounting, Tax, Treasury, FP&A, …) when there is no confident answer or values conflict.
  - **Conversation and service:**
    - `conversation.py` persists chat sessions for follow-up context, without letting history be a citable source;
    - `service.py` (`answer_question()`) orchestrates all of the above plus `describe_versions_used()`, which reports for each cited document its version, approval status and whether it is current.

- **Figure extraction and comparison (`app/figures`)** 🆕
  - **`extract_figure` (`extraction.py`):** reads one metric from one document. It retrieves within that document and puts first the table rows labelled with the metric's standard names, when the caller gives them. The model then names the source and copies the value as written. The code then:
    - verifies the value appears in that source; otherwise it is "not found", never invented;
    - re-cites a labelled table row when the model quoted unlabelled text;
    - **chooses the column from the row's own labels**: the requested period and its span, or else the most recent actual column, the quarter before year-to-date, never a budget or change column;
    - applies the scale the source itself states;
    - reports `period`, `period_coverage`, `entity` (with placeholders such as "Not specified" dropped) and `issues`.
  - **`find_exchange_rate`:** looks up a rate documented in the corpus.
  - **Comparison (`comparison.py`):** compares one metric across documents with deterministic arithmetic: variance against the baseline, reconciliation within `COMPARISON_TOLERANCE` (0.1 %) for the same period, change only for different periods, documented-rate currency conversion, and escalation when values don't reconcile.
  - **Export (`export.py`):** builds the Excel export.

- **Ratio engine (`app/ratios`)** 🆕
  - **Library (`formulas.py`):** 15 ratios in four categories (liquidity, solvency, profitability, efficiency) over 15 line items, each with accepted English/Spanish labels and plausible ranges. It also lists the combined totals ("Total liabilities and equity") that are never an input.
  - **Label checks (`mapping.py`):** normalizes labels (accents, `Total`, plural/singular, `, net`). A label that is another line item's name is "not found"; a non-standard name for the same item (`Short-Term Obligations`) holds the ratio for review.
  - **Calculation (`engine.py`):**
    - finds each input across the selected documents, in parallel (`RATIO_EXTRACTION_WORKERS`);
    - **derives** total liabilities (assets − equity) and gross profit (revenue − cost of sales) from same-document, same-period lines when the statement has no such line, citing both;
    - computes every ratio deterministically.
  - **Holding or refusing a ratio:**
    - **unavailable:** missing input, mixed companies or currencies, zero denominator;
    - **needs_review:** different periods or spans, non-standard labels, balances read from the cash flow statement, negative balances, implausible results.

- **Database** — PostgreSQL + `pgvector`.
  - **`Document`:** carries versioning (`version_group`, `version_number`, `approval_status`, `approved_at`, `is_current`, `superseded_by_id`), governance (`confidentiality_tag`) and `storage_path`.
  - **`Chunk`:** has its own `confidentiality_tag`, so sections can be classified independently of their document.
  - **`RetrievalAuditLog`:** stores ids **without foreign keys**, so audit history survives deletion of the source content.
  - **Migrations:** Alembic runs **0001 to 0012**. Comparison and ratios added no tables.

  | Migration | Purpose |
  |---|---|
  | 0001–0003 | Initial schema, drop ivfflat index, OpenAI embedding dimensions |
  | 0004–0006 | PDF support, PDF structured data (tables/references), chunk OCR confidence |
  | 0007 | Conversation sessions and messages |
  | 0008 | `is_current`, `superseded_by_id`, initial `confidentiality_tag` |
  | 0009 | `storage_path` |
  | 0010 | Restrictive confidentiality default, 64-char tags, chunk-level `confidentiality_tag` |
  | 0011 | `retrieval_audit_logs` |
  | 0012 | `version_group`, `version_number`, `approval_status`, `approved_at` (existing docs backfilled as `approved`) |

- **Configuration** 🆕 — Besides database, embedding and CORS settings, `config.py` / `.env` expose:
  - `RETRIEVAL_TOP_K` (8);
  - `RETRIEVAL_MIN_SCORE` (0.25, calibrated for `text-embedding-3-small`; 0 disables it);
  - `QUERY_TRANSLATION` (true);
  - `COMPARISON_TOLERANCE` (0.001);
  - `RATIO_EXTRACTION_WORKERS` (6);
  - `OPENAI_CHAT_MODEL` (`gpt-4o-mini`);
  - the PDF OCR and chunking settings.

- **Infrastructure** — `docker-compose.yml` defines three services: `postgres` (`pgvector/pgvector:pg16`), `api` (`alembic upgrade head` + uvicorn, with the `document_storage:/data/documents` volume and `hf_cache`), and `frontend` (Vite dev server, configurable via `FRONTEND_PORT`/`VITE_API_URL`). Named volumes: `postgres_data`, `hf_cache`, `document_storage`. Integration tests run against a separate database (`findoc_rag_test`), created, migrated and emptied by `tests/conftest.py`.