# DocuSense

DocuSense is a multi-document RAG application. You upload PDFs into a workspace, ask questions in chat, and get streamed answers that cite the source file and page. Retrieval is two-stage (vector search, then optional cross-encoder re-ranking), answers stay grounded in the uploaded documents, and the app records enough telemetry to compare chunking strategies, re-ranking, cost, and model quality.

The repo is a two-folder monorepo:

- `frontend/` — Next.js 16 app (App Router, NextAuth, Tailwind)
- `backend/` — FastAPI API and RAG pipeline
- `docker-compose.yml` — PostgreSQL 17 with pgvector

## Features

- **Workspaces.** Each signed-in user owns isolated workspaces. Documents, conversations, and eval data live inside a workspace.
- **PDF ingest.** Upload PDFs up to 50 MB. Processing runs in the background: extract text, chunk, embed, store. The UI polls status until a document is `ready` or `failed`.
- **Two chunking strategies.** New uploads use fixed-size token windows. Semantic (structure-aware) chunking can be added later per document and keeps heading/section titles.
- **Cited chat.** Ask across the whole workspace or a single document. Answers stream over SSE, include `[N]` citations, and abstain when the retrieved context cannot support an answer.
- **Conversation memory.** Follow-up questions are rewritten into standalone queries using recent turns, then answered with the conversation history in the generation prompt.
- **Cross-document synthesis.** Retrieval is workspace-scoped by default, so an answer can cite more than one PDF.
- **Document comparison.** Two semantically chunked PDFs are aligned by section title (then by embedding similarity) and compared section by section.
- **Eval dashboard.** Every chat query writes a retrieval log. The dashboard shows precision@k, MRR, rating coverage, cache hit rate, cost, RAGAS scores, and supports replaying past queries under a different chunking/re-rank configuration.
- **Cost, cache, and quality.** Semantic cache can reuse a prior answer for a paraphrased question. Context compression shrinks chunks before generation. RAGAS faithfulness and context precision are scored after the answer is delivered. A multi-model benchmark compares Gemini models on the same retrieved context.

## Architecture

```
Browser (Next.js)
  │  Google sign-in (NextAuth JWT)
  │  HS256 Bearer token (shared NEXTAUTH_SECRET)
  ▼
FastAPI
  ├── workspaces / documents / conversations
  ├── chat (SSE)
  ├── compare
  ├── eval + ratings + replay
  └── benchmark
        │
        ▼
PostgreSQL + pgvector          Gemini API              local models
  users, workspaces,             embeddings              PyMuPDF extract
  documents, chunks,             generation              MiniLM cross-encoder
  conversations, messages,       query rewrite           (re-rank + compress)
  retrieval_logs, ratings,       RAGAS judge
  semantic_cache,
  benchmark runs/results
```

Auth is a JWT bridge. NextAuth issues a session after Google sign-in. The frontend mints a short-lived HS256 token with the shared secret; FastAPI verifies it, upserts the user, and scopes every query to that user.

Uploaded files are stored on disk under `backend/uploads/`. Chunk embeddings are 768-dimensional vectors in pgvector, indexed with HNSW (`vector_cosine_ops`).

## RAG pipeline

### Ingest

1. PDF is saved and a document row is created with status `uploaded`.
2. Background job walks `extracting → chunking → embedding → ready` (or `failed` with an error message).
3. **Fixed chunking** (default on upload): tiktoken `cl100k_base`, 512-token windows, 64-token overlap, page numbers from character offsets.
4. **Semantic chunking** (optional rechunk): PyMuPDF block extraction with font sizes. Headings are detected by larger-than-body font size or numbered/lettered heading patterns (`8.`, `Section 2`, `Problem 3`, `Q3`). Sections are packed under a 512-token cap and keep a `section_title`.
5. Chunks are embedded in batches with `gemini-embedding-001` (`retrieval_document`, 768 dims).

### Query

1. If the conversation has history, rewrite the follow-up into a standalone question.
2. Embed the query (`retrieval_query`).
3. **Semantic cache:** if a prior query in the same workspace / document / chunking / re-rank scope is within cosine distance `0.08`, return the cached answer and skip retrieval + generation.
4. **Stage 1:** pgvector cosine search, top 20 chunks, filtered by workspace, optional document, and chunking strategy.
5. **Stage 2 (optional):** local cross-encoder `cross-encoder/ms-marco-MiniLM-L-6-v2` re-ranks those 20 and keeps the top 5. With re-ranking off, the first 5 stage-1 hits are used.
6. **Context compression:** each kept chunk is split into sentences, scored with the same cross-encoder, and trimmed toward 120 tokens per chunk (at least one sentence). Citations still point at the original chunk’s file and page.
7. Gemini generates a grounded answer that must cite sources as `[1]`, `[2]`, … or reply with a fixed `ABSTAIN:` message.
8. The stream ends with citations, abstain flag, retrieval log id, cache-hit flag, and estimated cost. RAGAS scoring then runs in the background.

Default generation model is `gemini-3.1-flash-lite`. The RAGAS judge is `gemini-3.5-flash-lite`.

## Tech stack

| Layer | Choice |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, NextAuth v5 (Google), Recharts |
| Backend | FastAPI, SQLAlchemy async + asyncpg, Alembic, Pydantic Settings |
| Database | PostgreSQL 17 + pgvector (HNSW) |
| Models | Gemini embeddings + generation; local MiniLM cross-encoder |
| PDF / NLP | PyMuPDF, tiktoken, sentence-transformers, RAGAS |

## Project structure

```
DocuSense/
├── docker-compose.yml
├── package.json                 # `npm run dev` starts backend + frontend
├── design.md                    # UI design system
├── frontend/
│   ├── app/                     # sign-in, dashboard, chat, compare, eval
│   ├── components/              # workspace, documents, chat, compare, eval, benchmark
│   ├── lib/api.ts               # typed API client + SSE chat
│   ├── auth.ts                  # NextAuth Google provider
│   └── .env.example
└── backend/
    ├── app/
    │   ├── main.py
    │   ├── config.py            # models, chunking, retrieval, cache, RAGAS, pricing
    │   ├── auth.py
    │   ├── routers/
    │   ├── pipeline/            # extract, chunk, embed, retrieve, rerank, compress, generate, compare, cache
    │   └── eval/                # precision/MRR, RAGAS, multi-model benchmark
    ├── alembic/versions/
    ├── tests/
    ├── requirements.txt
    └── .env.example
```

## Prerequisites

- Node.js 20+
- Python 3.11+ (the local venvs in this checkout are 3.14)
- Docker (for Postgres + pgvector)
- A [Google AI Studio](https://aistudio.google.com/apikey) API key
- A Google OAuth client (Web application)

## Setup

### 1. Database

```bash
docker compose up -d
```

This starts Postgres on `localhost:5432` with user `docusense`, password `docusense`, and database `docusense`.

### 2. Backend

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt

cp backend/.env.example backend/.env
```

Edit `backend/.env`:

```
DATABASE_URL=postgresql+asyncpg://docusense:docusense@localhost:5432/docusense
NEXTAUTH_SECRET=<same secret as the frontend>
GOOGLE_API_KEY=<your Gemini API key>
```

Generate a secret with:

```bash
openssl rand -hex 32
```

Apply migrations:

```bash
cd backend
alembic upgrade head
cd ..
```

### 3. Frontend

```bash
cp frontend/.env.example frontend/.env.local
```

Edit `frontend/.env.local`:

```
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=<same secret as the backend>
NEXT_PUBLIC_API_URL=http://localhost:8000
GOOGLE_CLIENT_ID=<Google OAuth client id>
GOOGLE_CLIENT_SECRET=<Google OAuth client secret>
```

In Google Cloud Console, add this authorized redirect URI:

```
http://localhost:3000/api/auth/callback/google
```

Install JS dependencies:

```bash
npm install
npm install --prefix frontend
```

The root `package.json` expects the Python interpreter at `.venv/bin/python` (repo root). If you created the venv under `backend/.venv` instead, start the API from `backend/` with that interpreter.

## Run

From the repo root:

```bash
npm run dev
```

That starts:

- API: [http://localhost:8000](http://localhost:8000) (`GET /healthz`)
- App: [http://localhost:3000](http://localhost:3000)

Or run them separately:

```bash
# terminal 1
cd backend
../.venv/bin/python -m uvicorn app.main:app --reload --port 8000

# terminal 2
npm run dev --prefix frontend
```

The first re-ranked query downloads the MiniLM cross-encoder (~85 MB). Later requests reuse the in-process model.

## Using the app

1. Open [http://localhost:3000](http://localhost:3000) and sign in with Google.
2. Create a workspace.
3. Upload one or more PDFs and wait until each document shows **Ready**.
4. Optionally run **Add semantic chunks** on a document. Chat can use semantic retrieval only when every in-scope ready document has semantic chunks. Comparison requires semantic chunks on both documents.
5. Open chat. Choose scope (all documents or one file), chunking strategy, and whether re-ranking is on. Answers stream in; click a citation chip to see the source excerpt and page.
6. Open **compare** to diff two semantically chunked PDFs by section.
7. Open **eval** to inspect retrieval logs, metrics, RAGAS scores, cost, and to run a model benchmark.

## API

All routes except `GET /healthz` require `Authorization: Bearer <token>`. Workspace routes also check that the workspace belongs to the current user.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/healthz` | Liveness |
| `GET/POST` | `/workspaces` | List / create workspaces |
| `PATCH/DELETE` | `/workspaces/{id}` | Rename / delete a workspace |
| `GET/POST` | `/workspaces/{id}/documents` | List / upload PDFs |
| `POST` | `/workspaces/{id}/documents/{doc_id}/rechunk` | Add semantic chunks (`{"strategy":"semantic"}`) |
| `DELETE` | `/workspaces/{id}/documents/{doc_id}` | Delete a document and its file |
| `GET/POST` | `/workspaces/{id}/conversations` | List / create conversations |
| `GET` | `/workspaces/{id}/conversations/{cid}/messages` | Conversation history |
| `DELETE` | `/workspaces/{id}/conversations/{cid}` | Delete a conversation |
| `POST` | `/workspaces/{id}/chat` | SSE chat (`token`, `done`, `error` events) |
| `POST` | `/workspaces/{id}/compare` | Section-aligned comparison |
| `GET` | `/workspaces/{id}/eval/metrics` | Precision@k, MRR, coverage, cost, RAGAS |
| `GET` | `/workspaces/{id}/eval/logs` | Paginated retrieval logs |
| `POST` | `/workspaces/{id}/eval/ratings` | Rate retrieved chunks (`1` relevant, `0` not) |
| `POST` | `/workspaces/{id}/eval/replay` | Re-run logged queries under a new config (retrieval only) |
| `POST` | `/workspaces/{id}/benchmark/run` | Start a multi-model benchmark (202) |
| `GET` | `/workspaces/{id}/benchmark/runs` | List recent benchmark runs |
| `GET` | `/workspaces/{id}/benchmark/runs/{run_id}` | Poll a run’s results and aggregates |

Chat request body:

```json
{
  "query": "What is the notice period?",
  "document_id": null,
  "chunking_strategy": "fixed",
  "rerank_enabled": true,
  "conversation_id": null
}
```

## Evaluation

Retrieval logs store stage-1 ids, stage-2 ids (when re-ranking is on), final chunk ids, latencies, model, rewritten-query flag, cache hit, token counts, cost, compression token counts, and RAGAS scores.

Human ratings are the ground truth for precision@k and MRR:

- **Precision@k** is computed only for queries where every top-k final chunk is rated.
- **MRR** uses the rank of the first chunk rated relevant.
- **Coverage** is the fraction of queries whose final chunks are fully rated, so the metrics are read against how much traffic was actually labeled.

Replay re-runs stored queries under a chosen `(chunking_strategy, rerank_enabled)` pair and writes new logs marked `is_replay`. That is the controlled A/B path for “fixed vs semantic” and “re-rank on vs off”.

RAGAS **faithfulness** (is the answer grounded in the retrieved context?) and **context precision** (were the retrieved chunks relevant?) are written onto the log after the SSE response finishes. Cache hits skip RAGAS because they reuse an already-scored answer.

The benchmark retrieves once per query, then generates with each configured model (`gemini-3.1-flash-lite`, `gemini-3.5-flash-lite`, `gemini-3.5-flash` by default) so latency, cost, and RAGAS scores isolate the generator. If you omit `queries`, the run uses recent distinct questions from that workspace’s retrieval logs (up to 50).

Cost figures are estimates from Gemini `usage_metadata` and the static price table in `backend/app/config.py`. They are for comparing configurations, not for billing.

## Configuration

Tunable defaults live in `backend/app/config.py` and can be overridden with environment variables of the same name.

| Setting | Default | Role |
| --- | --- | --- |
| `EMBEDDING_MODEL` | `models/gemini-embedding-001` | Document and query embeddings |
| `EMBEDDING_DIMS` | `768` | Vector width (must match the DB column) |
| `GENERATION_MODEL` | `gemini-3.1-flash-lite` | Chat, rewrite, and comparison |
| `CROSS_ENCODER_MODEL` | `cross-encoder/ms-marco-MiniLM-L-6-v2` | Re-rank and compression |
| `CHUNK_SIZE_TOKENS` / `CHUNK_OVERLAP_TOKENS` | `512` / `64` | Fixed chunker |
| `RETRIEVE_K` / `RERANK_N` | `20` / `5` | Stage-1 candidates / chunks sent to the generator |
| `MAX_UPLOAD_MB` | `50` | Upload cap |
| `CONVERSATION_HISTORY_TURNS` | `6` | Messages used for rewrite + generation |
| `SEMANTIC_CACHE_ENABLED` | `true` | Paraphrase cache |
| `SEMANTIC_CACHE_MAX_DISTANCE` | `0.08` | Cosine distance threshold |
| `CONTEXT_COMPRESSION_ENABLED` | `true` | Sentence-level prompt compression |
| `RAGAS_ENABLED` | `true` | Background quality scoring |
| `BENCHMARK_MODELS` | three Gemini models | Default benchmark set |

`NEXTAUTH_SECRET` must be identical in `backend/.env` and `frontend/.env.local`. CORS currently allows `http://localhost:3000` only.

## Tests

```bash
cd backend
../.venv/bin/python -m pytest tests/
```

The current suite covers semantic heading detection, numbered headings at body font size, the max-token cap, section titles, and block-level PDF extraction.

Frontend lint:

```bash
npm run lint --prefix frontend
```

## Data model

| Table | Contents |
| --- | --- |
| `users` | Google account upserted on first authenticated request |
| `workspaces` | Per-user document collections |
| `documents` | Filename, storage path, page count, status, chunking strategies |
| `chunks` | Text, page, offsets, strategy, optional section title, embedding |
| `conversations` / `messages` | Chat threads, citations, retrieval log ids |
| `retrieval_logs` | Per-query retrieval, generation, cost, cache, RAGAS telemetry |
| `chunk_ratings` | Relevance labels for eval metrics |
| `semantic_cache` | Query embedding → answer, scoped by retrieval config |
| `model_benchmark_runs` / `model_benchmark_results` | Multi-model comparison runs |

Deleting a workspace cascades to its documents, chunks, conversations, logs, cache entries, and benchmark rows.

## Notes

- Only PDF uploads are accepted.
- Document processing uses FastAPI background tasks. If the API process restarts mid-job, a document can remain in an in-progress status until it is deleted and uploaded again.
- Semantic cache is scoped to workspace, document, chunking strategy, and re-rank flag. Changing any of those is a cache miss.
- Comparison can take tens of seconds because it runs one model call per aligned section pair (identical section text skips the model).
- `backend/scripts_seed_and_benchmark.py` is a one-off local helper, not part of the running app.
