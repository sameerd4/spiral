# Spiral

Feedback ingestion, categorization, and AI-powered analytics. Ingest from tickets, reviews, surveys (Slack, CSV, JSON); normalize, categorize, and embed; serve via dashboard and RAG-backed chat.

**Scale:** 50k feedback/day, 10M historical records, 200 concurrent users. Mix of batch + real-time ingestion.

---

## What's working (verified)

| Component | Stack | Notes |
|-----------|--------|--------|
| **Ingestion** | FastAPI, Redis queue | POST /feedback (single + bulk); POST /feedback/csv. Normalizers: Slack, JSON, CSV → shared `Feedback` schema. IDs enqueued for processing. |
| **Worker** | Async worker, OpenAI embeddings | Consumes Redis queue; cleans text → rule-based categories → OpenAI embed → writes to PostgreSQL + pgvector. Logs: `Processing feedback <id>`, `Done`. |
| **Storage** | PostgreSQL 16 + pgvector | `feedback` (raw + embedding vector); `categorized_feedback` (feedback_id, category). Top-category counts for analytics. |
| **RAG Chat** | Query parse → vector search → LLM | Parse intent (category, time range); embed query; cosine search in pgvector; inject excerpts + category counts; OpenAI chat (e.g. gpt-5.4-mini) with `max_completion_tokens`. Returns 503 with clear message on quota/API errors. |
| **Dashboard** | Vite + React, port 5173 | **Chat:** question input → POST /chat → display answer. **Analytics:** GET /analytics/top-categories (7/30/90 days) → horizontal bar chart. **Feedback:** GET /feedback → list of receipts (source, status, raw_text). Proxy: `/api` → `http://localhost:8000`. |

---

## Architecture

```
Data sources (Slack, CSV, JSON) → Ingestion API → Queue (Redis/SQS)
    → Processing (clean → categorize → embed) → Storage (PostgreSQL + pgvector)
    → Dashboard & RAG Chat
```

## Quick start

```bash
# Backend
cd spiral && python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env   # set DATABASE_URL, REDIS_URL, OPENAI_API_KEY
docker compose up -d   # postgres, redis
# From repo root with venv activated (so .venv/bin is on PATH):
alembic upgrade head
uvicorn spiral.api.app:app --reload

# Worker (separate terminal, with venv activated)
python -m spiral.worker

# Dashboard (separate terminal; ensure API is running on 8000)
cd dashboard && pnpm install && pnpm dev
```

**Services:** API (8000), worker (consumes Redis), dashboard (5173, proxies /api → 8000). Docker: Postgres (5432), Redis (6379).

## API

| Method | Path | Purpose |
|--------|------|---------|
| POST | /feedback | Ingest one (`source`, `raw_text`, `user_id`) or bulk (`source`, `payload`). Returns `ids`, enqueues to Redis. |
| POST | /feedback/csv | Ingest CSV body; expects a text column (e.g. `text`, `raw_text`, `body`). |
| GET | /feedback | List feedback (optional: `source`, `user_id`, `processing_status`, `since`, `limit`, `offset`). |
| GET | /feedback/:id | Raw receipt: `raw_text`, `metadata`, `processing_status`, `categories`. |
| GET | /analytics/top-categories | Top categories; query params: `days`, `category_filter`, `limit`. |
| POST | /chat | RAG: body `{ "message": "..." }`. Returns `{ "answer": "..." }`. 503 on OpenAI quota/API errors. |
| GET | /health | Health check. |

## Project layout

- `spiral/api/` — FastAPI app, routes.
- `spiral/ingestion/` — Normalizers (Slack, CSV, JSON), validation.
- `spiral/queue/` — Queue abstraction (Redis).
- `spiral/processing/` — Pipeline: clean, categorize, embed.
- `spiral/storage/` — Feedback + categorized feedback DB, vector store.
- `spiral/rag/` — Query parsing, retrieval, chat.
- `spiral/categorization/` — Rules, embeddings, cluster labeling.
- `dashboard/` — React dashboard + chat UI.
