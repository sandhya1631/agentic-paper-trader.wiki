# Architecture — Technology Stack

## Language
**Python 3.11+** — standard for financial APIs, quantitative libraries, and LLM orchestration.

## API
**FastAPI / REST API** — asynchronous, with **Pydantic** models for typed request/response and broker-data validation.

## Broker Integration
**Alpaca Paper Trading API** — a lightweight async **httpx** client (`app/broker/alpaca.py`) handles account balances, positions, orders and the market clock, and only accepts the paper endpoint. **alpaca-py**'s historical-data client pulls market bars from the **Alpaca Data API** (IEX feed, newest 5-minute OHLCV bars for each symbol in the agent's watchlist; default AAPL, NVDA, SPY).

## Market Data + Math
**Pandas** — computes deterministic technical indicators in pure Python/Pandas (14-period RSI via Wilder's smoothing, 20- and 50-period SMA). Values are reproducible and auditable across runs (rounded floats, no NaNs). *(No `pandas-ta` dependency — the math is implemented directly in `app/market_data/indicators.py`.)*

## Agent / LLM Layer
**Abstracted LLM client factory** — a unified interface supporting a **local Ollama** model and two cloud providers, **OpenAI** and **Anthropic Claude** (#154), switchable via the `LLM_PROVIDER` environment variable without changing orchestration code. The default is Ollama (`llama3.1`, running on the host); OpenAI defaults to `gpt-4o-mini` and Claude to `claude-opus-5-5`. OpenAI and Claude are held to the decision schema by the provider's structured-output feature, and their errors are sanitized so API keys and response bodies never reach the logs or the audit trail. The LLM returns a single JSON `DecisionProposal` (symbol, BUY/SELL/HOLD, quantity, reasoning) that is schema-validated, with one repair attempt; it never executes trades directly. Its context includes the real paper account (cash, positions, open orders and market status) but never broker credentials (#172).

## Job Scheduling
**APScheduler + Celery / Redis** — **APScheduler**, running inside the API process, fires each agent's schedule (a configurable interval, **15 minutes** by default) and queues the cycle on **Redis** with a per-interval de-duplication key. A **Celery worker** runs it, skipping the tick when the market is closed (Alpaca clock `is_open`) or the kill switch is on, and evaluates each symbol in the agent's watchlist. There is no Celery Beat. A Postgres advisory lock lets only one cycle or sweep per agent run at a time, whether it was scheduled or triggered by hand (#156).

## Database
**PostgreSQL / SQLAlchemy (async)** — relational storage for trades, account equity history, LLM reasoning logs, and audit trails (including the kill-switch event log and an append-only `audit_events` log of agent-configuration changes).

## Authentication & Secrets
**JWT auth + encrypted credential vault** — bcrypt-hashed passwords with signed **JWT** tokens gating protected routes; Alpaca API keys stored with symmetric encryption (**Fernet**) and decrypted only at runtime for broker calls. A forgot/reset-password flow issues single-use tokens that expire after 30 minutes and are stored only as SHA-256 hashes; the reset link is logged in place of an email (#166).

## Frontend
**Next.js 15 + Tailwind CSS** — interactive dashboard showing real-time portfolio value, positions, live agent reasoning feeds, and operator controls (Trigger Now / Kill Switch), an approvals screen, a decision timeline that can be filtered by date, action, status and policy decision (#82), and Settings for the agent's watchlist and approval mode (#141, #138) plus an admin-only kill-switch history (#169). A centralized API client injects the JWT bearer token and handles 401s globally. Price and indicator charts use **Recharts**. Screens refresh by polling the REST API (there is no WebSocket).

## Testing
**PyTest** — automated test suite with emphasis on the deterministic safety guardrails (oversized-order, low-cash, and closed-market cases must fail at the guardrail layer).

## DevOps
**Docker & Docker Compose** — multi-container setup (frontend, backend/API, Celery worker, PostgreSQL, Redis; Ollama runs on the host and containers reach it via `host.docker.internal`) ensuring identical dev and evaluation environments via `docker compose up --build`.

## CI / CD
**GitHub Actions** — on every pull request to `main`, CI runs backend **Ruff** lint, **mypy** type-checking, and **PyTest** with coverage, plus the frontend **ESLint**, type-check, **Vitest** coverage and production **build** — enforcing a passing suite before merge. A separate **CD** workflow builds and pushes backend and frontend Docker images to **GHCR** on merge to `main`, and **pre-commit** hooks run the same lint/type checks locally. Cloud deployment runs on **Render** (backend) and **Vercel** (frontend), with the database on **Supabase**.
