# Architecture — Technology Stack

## Language
**Python 3.11+** — standard for financial APIs, quantitative libraries, and LLM orchestration.

## API
**FastAPI / REST API** — asynchronous, with **Pydantic** models for typed request/response and broker-data validation.

## Broker Integration
**Alpaca Paper Trading API** — a lightweight async **httpx** client (`app/broker/alpaca.py`) handles account balances, positions, orders and the market clock, and only accepts the paper endpoint. **alpaca-py**'s historical-data client pulls market bars from the **Alpaca Data API** (IEX feed, newest 5-minute OHLCV bars for each symbol in the agent's watchlist; default AAPL, NVDA, SPY).

## Market Data + Math
**Pandas** — computes deterministic technical indicators in pure Python/Pandas: 14-period RSI (Wilder's smoothing), 20- and 50-period SMA, MACD (12/26/9) with its signal line and histogram, 14-period ATR, 20-bar relative volume, and a trend regime (UPTREND, DOWNTREND or RANGE, from the SMA-20/50 cross and the SMA-20 slope) (#174). With fewer than 50 closes the indicators are empty and the prompt requires a HOLD. Values are reproducible and auditable across runs (rounded floats, no NaNs). *(No `pandas-ta` dependency — the math is implemented directly in `app/market_data/indicators.py`.)*

## Agent / LLM Layer
**Abstracted LLM client factory** — a unified interface supporting a **local Ollama** model and two cloud providers, **OpenAI** and **Anthropic Claude** (#154), switchable via the `LLM_PROVIDER` environment variable without changing orchestration code. The default is Ollama (`llama3.1`, running on the host); OpenAI defaults to `gpt-4o-mini` and Claude to `claude-opus-5-5`. OpenAI and Claude are held to the decision schema by the provider's structured-output feature, and their errors are sanitized so API keys and response bodies never reach the logs or the audit trail. A user can store their own OpenAI or Claude key in Settings, encrypted with Fernet; their cycles then use that key with the server's model for that provider, and without one the server's LLM is used (`LLM_SERVER_KEY_FALLBACK`, on by default) (#191). Ollama is held to the same schema through its `format` option, and its request timeout and keep-alive (180 s and 10 min by default) can be overridden per agent in Settings (#203). Only Ollama and Claude are tested: OpenAI has been out of scope since Nov 30, although the deployed backend still runs `gpt-4o-mini`. The LLM returns a single JSON `DecisionProposal` (symbol, BUY/SELL/HOLD, quantity, reasoning) that is schema-validated, with one repair attempt; it never executes trades directly. Its context includes the real paper account (cash, positions, open orders and market status) but never broker credentials (#172). Each agent trades with one of seven versioned strategy prompts (S-001 Momentum Confluence, S-002 RSI & SMA Crossover, S-003 Conservative Trend Following, S-004 Volume-Confirmed Breakout, S-005 Range-Bound Mean Reversion, S-006 Momentum Continuation, S-007 Capital Preservation), or with DYNAMIC, which picks one each cycle from data quality, the market regime and relative volume and records why (#174). An operator chooses the strategy in Settings, and every change is audited (#189). An offline replay (`POST /agent/replay`) scores a strategy on historical bars without trading (#194). It is OPERATOR-only (#188), and every sample is a real LLM call (billed with a cloud provider). If the model can't be reached, a manual cycle answers 503 and the cycle records `LLM_UNAVAILABLE` (#160).

https://github.com/user-attachments/assets/49d40f6e-2b12-4f82-b793-34378a6c7292

*Settings → Strategy: Conservative Trend Following (S-003). Every change is audited.*

![Nov 18 audit trail: policy table for the DYNAMIC strategy's SELL of 10 NVDA](https://github.com/user-attachments/assets/b8400fb7-f2a9-4add-8c8d-1f478250fd5b)
*DYNAMIC picked S-007 for this cycle and recorded why (Nov 18, 2026). The red "LLM: Unreachable" pill reports the server's local model, which was off that day; the cycle used the user's Claude key.*

## Job Scheduling
**APScheduler, with Celery / Redis or inline** — **APScheduler**, running inside the API process, fires each agent's schedule (a configurable interval, **15 minutes** by default). With `SCHEDULER_EXECUTOR=celery` (the default, used locally and in Docker Compose) it queues the tick on **Redis** with a per-interval de-duplication key, and a **Celery worker** runs it. With `SCHEDULER_EXECUTOR=inline` (#184) the API process runs the tick itself and Redis is optional. We chose inline for production, because Render's free tier has no background worker; a GitHub Actions keep-alive pings the API during market hours so the free instance doesn't sleep. Either way, each tick first refreshes the agents' unfinished orders from Alpaca, picking up fills and cancels (#215). The watchlist sweep itself is skipped when the market is closed (Alpaca clock `is_open`) or the kill switch is on, and it evaluates each symbol in the agent's watchlist. There is no Celery Beat. A Postgres advisory lock lets only one cycle or sweep per agent run at a time, whether it was scheduled or triggered by hand (#156). Cycles cut off by a restart are recovered at startup and at the next cycle's gate: one that never reached execution is marked `FAILED/INTERRUPTED`, and one cut off while `EXECUTING` is reconciled against Alpaca, never resubmitted, once it is 10 minutes old (#185, #211). The owner can cancel a manual cycle while it is still collecting data, reasoning or validating (#199).

![Autonomous schedule card: Running, every 15 minutes, next run 9:36:02 AM](https://github.com/user-attachments/assets/61f47861-149c-485d-9f47-5f83ba49a50c)
*Per-agent schedule on Dec 1, 2026: running every 15 minutes. Ticks are skipped while the market is closed.*

## Database
**PostgreSQL / SQLAlchemy (async) + Alembic** — relational storage for trades, account equity history, LLM reasoning logs, and audit trails (including the kill-switch event log and an append-only `audit_events` log of agent-configuration changes). Schema changes are Alembic migrations (#122): the container entrypoint runs `alembic upgrade head` on every start, including each Render deploy, and CI checks that the models match the migrations (`alembic check`).

## Authentication & Secrets
**JWT auth + encrypted credential vault** — bcrypt-hashed passwords with signed **JWT** tokens gating protected routes; Alpaca API keys and users' own AI provider keys (#191) stored with symmetric encryption (**Fernet**) and decrypted only at runtime for broker and LLM calls. A forgot/reset-password flow issues single-use tokens that expire after 30 minutes and are stored only as SHA-256 hashes; the reset link is logged in place of an email (#166). Users are VIEWER, OPERATOR or ADMIN: running the agent, starting a schedule and approving trades need OPERATOR or ADMIN, and the kill switch needs ADMIN. New users start as VIEWER and are promoted with a database update (there is no role screen).

## Frontend
**Next.js 15 + Tailwind CSS** — a portfolio dashboard built on Alpaca's portfolio history (a value chart, P&L and cash cards, holdings with allocation, closed positions, a trade history whose agent orders link to their cycle, and the recent decisions; it refreshes every 15 s) (#226), a positions page, an approvals screen, a decision timeline that can be filtered by date, action, status and policy decision (#82), and Settings with the user's AI key (#191), the agent's watchlist, approval mode, strategy and Ollama options (#141, #138, #189, #203), a strategy-replay card (#194), Trigger Now, the Autonomous schedule card and, for admins, the kill switch and its history (#169). The timeline also shows each cycle's strategy and estimated token usage (#195), and a running manual cycle can be cancelled (#199). A centralized API client injects the JWT bearer token and handles 401s globally. Price and indicator charts use **Recharts**. Screens refresh by polling the REST API (there is no WebSocket).

![Dashboard: portfolio value, equity chart and P&L cards](https://github.com/user-attachments/assets/9e86f87b-3895-43d7-8b57-42d6ccea5116)
*Dashboard (Dec 1, 2026): portfolio value and range chart from Alpaca's portfolio history. The totals cover the paper account's whole history.*

![Dashboard holdings table with allocation bars and trade statistics](https://github.com/user-attachments/assets/7df25fab-c373-4583-b9a9-339f2f811c14)
*Holdings with each position's allocation, plus trade statistics.*

## Testing
**PyTest** (against a real PostgreSQL) and **Vitest** — automated backend and frontend suites, with emphasis on the deterministic safety guardrails (oversized-order, low-cash, and closed-market cases must fail at the guardrail layer, and an illegal-order suite asserts that no rejected order reaches the broker).

## DevOps
**Docker & Docker Compose** — multi-container setup (frontend, backend/API, Celery worker, PostgreSQL, Redis; Ollama runs on the host and containers reach it via `host.docker.internal`) ensuring identical dev and evaluation environments via `docker compose up --build`. Compose fills in `DATABASE_URL`, `CREDENTIAL_ENCRYPTION_KEY` and the other settings from a root `.env` or a file passed with `--env-file` (none is checked in), and the backend and worker containers apply the database migrations as they start. The documented local run (`docs/demo-runbook.md`) starts only Postgres and Redis this way (`docker compose --env-file backend/.env up -d postgres redis`) and runs the API and frontend on the host.

## CI / CD
**GitHub Actions** — on every pull request to `main` and every push to `main`, CI runs backend **Ruff** lint, **mypy** type-checking, the **Alembic** migrations on a fresh database plus `alembic check`, and **PyTest** with coverage, plus the frontend **ESLint**, type-check, **Vitest** coverage and production **build** — enforcing a passing suite before merge. A separate **CD** workflow builds and pushes backend and frontend Docker images to **GHCR** on merge to `main`, and **pre-commit** hooks run the same lint/type checks locally. Cloud deployment runs on **Render** (backend) and **Vercel** (frontend), with the database on **Supabase**; Render and Vercel each build and deploy `main` themselves on every merge, not from the GHCR images. An opt-in **Integration Tests** workflow runs the live-service tier on demand, or nightly when a repository variable opts a service in (#100), and a **keep-alive** workflow pings the production API during market hours.
