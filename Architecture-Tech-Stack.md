# Architecture — Technology Stack

## Language
**Python 3.11+** — standard for financial APIs, quantitative libraries, and LLM orchestration.

## API
**FastAPI / REST API** — asynchronous, with **Pydantic** models for typed request/response and broker-data validation.

## Broker Integration
**alpaca-py** — stable REST API wrapper for account balances, order execution, and paper-sandbox endpoints. Market bars are pulled from the **Alpaca Data API** (5-minute OHLCV for the watchlist, e.g. AAPL, NVDA, SPY).

## Market Data + Math
**Pandas** — computes deterministic technical indicators in pure Python/Pandas (14-period RSI via Wilder's smoothing, 20- and 50-period SMA). Values are reproducible and auditable across runs (rounded floats, no NaNs). *(No `pandas-ta` dependency — the math is implemented directly in `app/market_data/indicators.py`.)*

## Agent / LLM Layer
**Abstracted LLM client factory** — a unified interface supporting a cloud provider (**OpenAI**) and a **local Ollama** model, switchable via the `LLM_PROVIDER` environment variable without changing orchestration code. The LLM only emits structured JSON tool calls (`place_order`, `hold`); it never executes trades directly.

## Job Scheduling
**Celery + Celery Beat / Redis** — Celery Beat triggers discrete agent decision cycles every **15 minutes** during US market hours (guarded by a market-clock `is_open` check); Redis backs the task queue.

## Database
**PostgreSQL / SQLAlchemy (async)** — relational storage for trades, account equity history, LLM reasoning logs, and audit trails.

## Authentication & Secrets
**JWT auth + encrypted credential vault** — bcrypt-hashed passwords with signed **JWT** tokens gating protected routes; Alpaca API keys stored with symmetric encryption (**Fernet**) and decrypted only at runtime for broker calls.

## Frontend
**Next.js 15 + Tailwind CSS** — interactive dashboard showing real-time portfolio value, positions, live agent reasoning feeds, and operator controls (Trigger Now / Kill Switch). A centralized API client injects the JWT bearer token and handles 401s globally. *(A charting library — e.g. **Recharts** — is planned for the equity/performance views but is not yet installed; the data-bound dashboard screens are in progress in Sprint 3.)*

## Testing
**PyTest** — automated test suite with emphasis on the deterministic safety guardrails (oversized-order, low-cash, and closed-market cases must fail at the guardrail layer).

## DevOps
**Docker & Docker Compose** — multi-container setup (frontend, backend/API, Celery worker, PostgreSQL, Redis, Ollama) ensuring identical dev and evaluation environments via `docker compose up --build`.

## CI / CD
**GitHub Actions** — on every pull request, CI runs backend **Ruff** lint, **mypy** type-checking, and **PyTest** with coverage, plus the frontend **ESLint**, type-check, **Vitest** coverage and production **build** — enforcing a passing suite before merge. A separate **CD** workflow builds and pushes backend and frontend Docker images to **GHCR** on merge to `main`, and **pre-commit** hooks run the same lint/type checks locally. Cloud deployment runs on **Render** (backend) and **Vercel** (frontend), with the database on **Supabase**.
