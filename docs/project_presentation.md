# DataLens Project Presentation

## 1. Problem & Value
- Growing data estates make it hard for teams to find, understand, and trust tables.
- DataLens acts as an intelligent data dictionary: connect, inspect schema/DQ, chat with AI.
- Benefits: faster discovery, fewer tribal-knowledge gaps, safer self-service analytics.

## 2. High-Level Architecture
- **Frontend (React + Vite + TS)**: Connect UI, chat, schema/table explorers, DQ views.
- **Backend (FastAPI + SQLAlchemy)**: Connection mgmt, schema/DQ extraction, AI docs, vector search.
- **Connectors**: PostgreSQL + MySQL (SQLAlchemy reflection).
- **Vector Store**: FAISS with SentenceTransformers embeddings for semantic search.
- **AI**: Groq API for table descriptions and chat.

## 3. Backend Overview
- Entry: `main.py` (FastAPI), routes under `api/routes`.
- Key routes:
  - `POST /connect-db`: connect via PostgreSQL or MySQL URL (PyMySQL driver for MySQL).
  - `GET /tables`, `GET /tables/{table}`: schema & constraints.
  - `GET/POST /tables/{table}/dq`: data-quality profiling.
  - `POST /generate-docs`: AI docs + vector indexing.
  - `POST /chat`: AI chat over retrieved context.
- Core modules: `core/database.py`, `connectors/postgres.py`, `connectors/mysql.py`, `services/{introspection, dq_engine, ai_engine, vector_store, docs_generator}`.

## 4. Frontend Overview
- Tech: React + TypeScript + Vite, CSS modules.
- Pages: Connect, Chat, Table details (columns, FK, DQ, relationships), Lineage graph.
- Uses `src/api/client.ts` for REST calls; stores connection state in context.
- Build: `npm install`, `npm run dev` (dev) / `npm run build` (prod).

## 5. Data Flow (Connect → Explore → Doc)
1) User submits connection string → backend tests/opens engine → stores active connector.
2) Tables endpoint lists schema; table endpoint reflects columns/PK/FK/constraints.
3) DQ engine computes row counts, null/distinct %, min/max/mean, PK dup %, freshness.
4) Docs generator: AI summary + vector store ingestion for semantic search.
5) Chat: embed question → FAISS retrieval → Groq model → response + suggested SQL.

## 6. MySQL Support Notes
- Accepts `mysql+pymysql://user:pass@host:3306/dbname` (auto-normalizes `mysql://`).
- Skips MySQL system schemas when listing tables.

## 7. Setup & Run
- Backend: `cd Backend && pip install -r requirements.txt && uvicorn main:app --reload`.
- Frontend: `cd Frontend && npm install && npm run dev`.
- Env: set `GROQ_API_KEY` for AI; provide DB reachable from backend.

## 8. Testing
- Backend: `python -m pytest` (currently includes Groq connectivity test stub).
- Frontend: `npm run build` for type-check + bundle.

## 9. Security & Ops
- DB creds provided at connect-time; no long-term storage shown.
- Pooling via SQLAlchemy QueuePool; pre-ping enabled.
- Add HTTPS + auth (not included) for production.

## 10. Roadmap Ideas
- Add auth/roles; audit logging.
- More connectors (MSSQL, Snowflake, BigQuery).
- Incremental lineage, column-level stats, PII detection.
- Caching for introspection results; background DQ scheduler.

## 11. Demo Script (5–7 min)
- Connect to sample DB (Postgres or MySQL).
- Show tables list → open a table → columns/PK/FK view.
- Run DQ; show null/distinct and PK duplicates.
- Generate AI description; show stored doc.
- Ask chat: "Which tables have customer email?" → show answer + suggested SQL.
- (Optional) Lineage graph to illustrate relationships.

## 12. Slide Tips (if converting to PPT)
- Use 12–14 slides; 1–2 bullets per line; keep screenshots of Connect, Table, DQ, Chat pages.
- Include an architecture diagram with frontend/backend/connectors/vector store/AI.
- Highlight MySQL + PostgreSQL support and AI-assisted docs/chat.
