# FinDoc Retriever

> Ask your financial documents anything — get answers you can trust, cited to the exact source.

**FinDoc Retriever** is a Retrieval-Augmented Generation (RAG) platform that lets financial analysts ask natural-language questions across their Excel workbooks and PDF reports, and get back accurate answers with an exact citation — document, sheet/cell, or page/table/note — that can be verified in seconds.

---

## Why this project exists

Financial analysts spend hours manually digging through dozens of Excel models and PDF reports, scattered across different versions, confidentiality tiers, and systems, just to find and reconcile a single figure — and even then they can rarely be sure whether that number is the current, approved version.

**FinDoc Retriever exists to close that gap: one place to ask, one trustworthy answer, always traceable back to its source.**

## Product Goal

> Establish FinDoc Retriever as the trusted single point of access to an organization's financial documents: a platform where financial analysts can ask questions in natural language across every Excel workbook and PDF report uploaded to the system and receive accurate, fully-cited answers — verifiable against the original source in seconds — grounded in the current approved source of truth, respecting confidentiality and access boundaries, and reachable through the tools (SharePoint, Google Drive, ERP/EPM, corporate SSO) analysts already work in every day.

📄 Full detail: [Product Goal](Product-Goal)

---

## Project status

*Snapshot as of the last sprint review — 6 of 25 user stories completed, 1 partial, 18 planned.*

| Sprint | Goal | Status |
|---|---|---|
| Sprint 1 | Produce the initial version of the product backlog | ✅ Done |
| Sprint 2 | Refine the Sprint 1 backlog: split epics into stories, complete acceptance criteria & scenarios | ✅ Done |
| Sprint 3 | Build the Excel & PDF ingestion pipeline and the retrieval (RAG) engine | ✅ Done |
| Sprint 4 | Complete the backend QA engine and ship the chat + source verification UI | ✅ Done |
| Sprint 5 | Enforce document governance: confidentiality-based access filtering and correct-version selection | ✅ Done |
| Sprint 6 | Deliver source retrieval, ratio calculation, and cross-document comparison | ✅ Done |
| Sprint 7 | Add source-tier prioritization, access audit logging, ratio trends and dashboard, and start automatic repository sync | 🔜 Planned |

📄 Full detail: [Sprint Goals](Sprint-Goals) · [Sprint 1](Sprint-1) · [Sprint 2](Sprint-2) · [Sprint 3](Sprint-3) · [Sprint 4](Sprint-4) · [Sprint 5](Sprint-5) · [Sprint 6](Sprint-6) · [Sprint 7](Sprint-7)

---

## Key capabilities

- 💬 **Natural-language Q&A** with an exact citation attached to every answer
- 🔍 **Source verification panel** — open the original Excel cell or PDF page behind any figure
- 📊 **Cross-document & cross-period comparison** with automatic discrepancy highlighting
- 📈 **Automated financial ratios** (ROE, ROA, EBITDA margin, current ratio, and more) with full traceability
- 🔐 **Confidentiality tiers & role-based access control** for restricted content
- 🗂️ **Version control & source-of-truth prioritization** (ERP/EPM > approved reports > internal reports)
- 🔗 **Corporate integrations**: SharePoint / Google Drive sync, ERP/EPM (SAP, Hyperion), SSO, and escalation notifications (Email / Teams / Slack)

## Tech stack (short version)

- **Backend:** Python 3.11 + FastAPI, SQLAlchemy 2.0 + Alembic
- **Frontend:** React 18 + TypeScript, built with Vite
- **Database:** PostgreSQL 16 + **pgvector** for semantic search (psycopg 3)
- **Ingestion:** openpyxl (Excel) · pypdf + PyMuPDF + Tesseract OCR — `eng`+`spa` (PDF, with native-text/OCR fallback per page). Financial tables in PDFs and Excel are labeled by column and period, in English and Spanish.
- **QA orchestration:** LangGraph + LangChain (OpenAI `gpt-4o-mini`), with a triage → clarify / generate → ground-and-validate pipeline
- **Retrieval:** cosine-similarity ranking with a relevance floor (`RETRIEVAL_MIN_SCORE`), confidentiality and version filtering applied in SQL, and bilingual (EN↔ES) multi-document search
- **Financial analysis:** deterministic ratio engine (15 standard ratios) and cross-document comparison, with numeric verification of every figure against its cited source; Excel export with openpyxl
- **Embeddings:** OpenAI (`text-embedding-3-small`) or local `sentence-transformers` (CPU-only torch build) — switchable via `EMBEDDING_PROVIDER`
- **Infrastructure:** Docker + Docker Compose (`pgvector/pgvector:pg16`, Node 20 for the frontend), Alembic migrations
- **Testing:** pytest (backend) and Vitest + Testing Library (frontend), with deterministic fake embeddings for CI (DB-dependent tests skip automatically if Postgres/pgvector isn't reachable)
---

## Explore the wiki

**🎯 Objectives**
- [Product Goal](Product-Goal)
- [Sprint Goals](Sprint-Goals) — [Sprint 1](Sprint-1) · [Sprint 2](Sprint-2) · [Sprint 3](Sprint-3) · [Sprint 4](Sprint-4) · [Sprint 5](Sprint-5) · [Sprint 6](Sprint-6) · [Sprint 7](Sprint-7)

**📖 Documentation**
- [Architecture](Architecture)

---

## Repository

- **GitHub:** `VectorRes/FindDocRetriever`
