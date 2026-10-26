# Architecture — FinDoc Retriever

FinDoc Retriever is an assistant for the finance team. It reads the company's financial documents (Excel workbooks and PDFs), answers questions about them with a citation for every figure, compares figures across documents and calculates financial ratios — while making sure each person only sees what they are allowed to see.

## The big picture

## The big picture

```mermaid
flowchart TB
    USERS(["<b>👥 USERS</b><br/>finance analysts · reviewers · administrators"])

    FE["<b>🖥️ FRONTEND</b><br/><i>the web page people use</i><br/><br/>Chat · Compare · Ratios · Dashboard<br/>Documents · Repositories · Audit"]

    BE["<b>⚙️ BACKEND</b><br/><i>the server that does the work</i><br/><br/>reads documents · searches them<br/>writes answers with citations · calculates ratios<br/>controls who can see what"]

    DB[("<b>🗄️ DATABASE</b><br/><i>where everything is kept</i><br/><br/>documents · search index<br/>history · audit log")]

    AI["<b>🤖 OpenAI</b><br/><i>outside service</i><br/>the AI model"]
    REPOS["<b>📁 SharePoint · Google Drive</b><br/><i>outside service</i><br/>the company's folders"]
    MON["<b>📈 Langfuse</b><br/><i>outside service</i><br/>monitoring"]

    USERS -->|"use it in the browser"| FE
    FE -->|"sends each request"| BE
    BE -->|"saves and reads"| DB
    BE -.->|"asks it to read and write text"| AI
    REPOS -.->|"new and edited files"| BE
    BE -.->|"records each step"| MON

    classDef users fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#1e293b
    classDef fe fill:#dbeafe,stroke:#1e40af,stroke-width:2px,color:#1e293b
    classDef be fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#1e293b
    classDef db fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#1e293b
    classDef ext fill:#fff7ed,stroke:#c2410c,stroke-width:1px,stroke-dasharray:5 5,color:#1e293b
    class USERS users
    class FE fe
    class BE be
    class DB db
    class AI,REPOS,MON ext
```

Read it from top to bottom: people use the **frontend** (the web page), which sends every request to the **backend** (the server that does the work), which keeps everything in the **database**. The dashed boxes are **outside services** the backend relies on: OpenAI writes the text, SharePoint and Google Drive supply documents automatically, and Langfuse records each step so problems can be investigated.

Solid arrows are what people and documents do; dotted arrows are outside services FinDoc relies on.

## What each part does

| Part | In plain words |
|---|---|
| **Web app** | What people use in the browser. **Chat** answers questions; **Compare** puts one figure from several documents side by side; **Ratios** calculates liquidity, solvency, profitability and efficiency ratios; **Dashboard** shows key ratios period by period and their trend; **Repositories** connects SharePoint and Google Drive folders; **Documents** lists every file, its versions and who may see it; **Audit** shows who tried to access what. |
| **Reads documents** | Turns each Excel or PDF into small, searchable pieces (a table row, a paragraph), keeping track of the page or cell each one came from. Files arrive by upload or automatically from connected folders. |
| **Finds the relevant passages** | For each question, picks the pieces that best match — in English or Spanish — and puts first the documents of the company the question names. |
| **Writes answers with citations** | The AI model drafts the answer only from those pieces. FinDoc then checks it: every statement must cite a source and every figure must appear in it; anything else is removed. If the question is ambiguous it asks which company or period you mean; if it isn't sure, it says so and suggests a team to consult. |
| **Calculates figures & ratios** | Finds each figure in the documents and does the arithmetic itself (not the AI), so results are exact and every input is cited. Ratios that can't be calculated say what's missing instead of showing a blank. |
| **Safeguards** | See the next section. |
| **Document library** | Keeps the original files, the searchable index, every version of each document, conversation history and the audit trail. |
| **AI model (OpenAI)** | Reads and writes text. It never decides who can see a document and never does the arithmetic. |
| **Monitoring (Langfuse)** | Records each step of every answer (what was searched, what the AI received and replied, how long it took), so the team can investigate a wrong or slow answer. Runs on the company's own machines. |
| **Company repositories** | SharePoint and Google Drive folders the team connects. New and edited files appear in FinDoc automatically, and access changes made there are reflected in FinDoc. |

## Safeguards

- **Who can see what.** Every document has a classification (public, internal, restricted, restricted for legal, compensation…). Each role sees only what it's allowed to; restricted content is never shown or sent to the AI, and answers say when something was left out.
- **Approved versions.** A new upload is a draft; answers use the latest approved version, and say which version they used.
- **Most trusted sources first.** ERP/EPM data ranks above official reports, which rank above internal reports. When a lower-ranked source or a draft had to be used, the answer warns about it.
- **Repository access stays in sync.** If a file's sharing changes in SharePoint or Google Drive, its access in FinDoc changes on the next sync; a file deleted there stops answering questions.
- **One bad file never blocks the rest.** A file that fails to sync is retried automatically, and flagged for manual review if it keeps failing.
- **Audit trail.** Every access — allowed or denied — is recorded, and administrators can review and export it.

## How a question gets answered

1. You ask a question in the Chat.
2. FinDoc finds the most relevant pieces of the documents **you are allowed to see**.
3. The AI drafts an answer using only those pieces, citing each one.
4. FinDoc checks every statement and figure against its source, and rates its confidence.
5. You get the answer with clickable citations to the exact page or cell, plus any warnings (draft source, lower-ranked source, restricted information, low confidence).

## How documents get in

- **Upload** an Excel or PDF from the Documents panel, or
- **Connect a folder** in SharePoint or Google Drive (by signing in with your Microsoft or Google account). FinDoc checks it every 15 minutes for new, edited and deleted files and for access changes.

## For developers

| Part of the picture | Where it lives |
|---|---|
| Web app | `frontend/` (React + Vite) |
| Reads documents | `backend/app/ingestion/`, `backend/app/sync/` (repositories, sign-in, retries) |
| Finds the relevant passages | `backend/app/retrieval/`, `backend/app/qa/query_expansion.py` |
| Writes answers with citations | `backend/app/qa/` (LangGraph agent, grounding, confidence, source hierarchy) |
| Calculates figures & ratios | `backend/app/figures/`, `backend/app/ratios/`, `backend/app/dashboard/` |
| Safeguards | `backend/app/retrieval/access.py`, `backend/app/versioning.py`, `backend/app/source_tiers.py`, `backend/app/audit.py`, `backend/app/sync/permissions.py` |
| Document library | PostgreSQL + pgvector, file storage volume (`docker-compose.yml`) |
| Monitoring | `backend/app/observability.py`, Langfuse services in `docker-compose.yml` |

Everything runs with `docker compose up`; details are in the README.