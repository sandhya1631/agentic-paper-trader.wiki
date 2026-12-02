# Data Sources

*Written December 1, 2026 from the code on `main` @ `8ab332e`. Settings are environment variables read by `backend/app/core/config.py`; only their names are given here.*

| Source | What the app reads or writes | Configured by | When it fails |
|---|---|---|---|
| Alpaca market data | 5-minute IEX bars | `ALPACA_API_KEY`, `ALPACA_API_SECRET`, `DEFAULT_BAR_LIMIT`, `DEFAULT_TIMEFRAME_MINUTES`, `MAX_MARKET_DATA_AGE_MINUTES`, `MAX_RETRY_ATTEMPTS`, `RETRY_BACKOFF_SECONDS` | The symbol is `NO_DATA` and the prompt mandates HOLD |
| Alpaca paper trading API | Account, positions, orders, clock, portfolio history; submits orders | `ALPACA_PAPER_BASE_URL`, each user's own keys, `CREDENTIAL_ENCRYPTION_KEY` | `account_data: UNAVAILABLE` and HOLD; no order without a fresh, passing evaluation |
| LLM provider | One JSON decision per cycle | `LLM_PROVIDER`, `OLLAMA_*`, `ANTHROPIC_*`, `OPENAI_*`, `LLM_SERVER_KEY_FALLBACK` | Cycle `FAILED` with `LLM_UNAVAILABLE` or `LLM_OUTPUT_INVALID` |
| PostgreSQL | All of the app's own state ([Data Model](../wiki/data-model)) | `DATABASE_URL`, `DATABASE_ECHO` | The container doesn't start if a migration fails |
| Redis | Scheduler queue and tick history | `REDIS_URL`, `SCHEDULER_EXECUTOR` | Optional in `inline` mode |

## Alpaca market data

- **What:** OHLCV bars from Alpaca's Data API through alpaca-py (`backend/app/market_data/alpaca_client.py`): the **IEX** feed, a **5-minute** timeframe and the newest **50** bars per symbol (`DEFAULT_BAR_LIMIT`, `DEFAULT_TIMEFRAME_MINUTES`) in a 30-day window. Bars are requested newest-first (`sort=desc`, #151) and put back in time order. These calls use the server's `ALPACA_API_KEY` / `ALPACA_API_SECRET`, not the user's keys. A scheduled sweep reads the whole watchlist once per tick.
- **Use:** `backend/app/market_data/indicators.py` computes RSI-14, SMA-20/50, MACD, ATR-14, relative volume and a regime; it needs at least 50 closes. The prompt also gets the last 12 bars.
- **Freshness:** the context marks each symbol FRESH or STALE against `MAX_MARKET_DATA_AGE_MINUTES` (default 15), and the prompt says HOLD on stale data. The binding check is P-004: before any order, `backend/app/agent/approval.py` re-reads 75 bars with the user's keys and denies the order if the latest bar is more than 600 s old.
- **Failures:** HTTP 429 is retried with exponential backoff (`MAX_RETRY_ATTEMPTS`, `RETRY_BACKOFF_SECONDS`). Missing env keys or a failed fetch leave the symbol with no bars: it is `NO_DATA`, and the prompt mandates HOLD. With fewer than 50 closes the indicators are `null`, which also means HOLD. `GET /market-data/bars?validate=true` runs `backend/app/market_data/validation.py` (empty or too few bars, duplicate or out-of-order timestamps, bad prices or volume) and returns 422; agent cycles don't use that check.

## Alpaca paper trading API

- **What:** `backend/app/broker/alpaca.py` (httpx, 10 s timeouts) reads `/v2/account`, `/v2/positions`, `/v2/orders` (open and all, paged), `/v2/clock`, `/v2/account/portfolio/history` (the dashboard, #226) and an order by `client_order_id` (reconciliation, #63). Each user's own keys, stored encrypted with `CREDENTIAL_ENCRYPTION_KEY` (Settings → `POST /accounts/alpaca`), drive the model's live context, the policies and the orders. The scheduler's market-open check uses the env keys. In development (`APP_ENV=development`), a user with no account gets the env keys on broker routes.
- **Writes:** `POST /v2/orders`, only from `backend/app/broker/gateway.py:submit_approved_order` (after every policy passes and the policy token verifies, #123) and from the manual order ticket `POST /api/v1/broker/orders` (kill switch only).
- **Paper only:** `backend/app/core/paper_guard.py` accepts only `https://paper-api.alpaca.markets`, both when Settings load (`ALPACA_PAPER_BASE_URL`) and whenever an `AlpacaClient` is built. `trading_accounts` has a CHECK on `is_paper`, and P-001 checks it again.
- **Failures:** if the live account can't be read (no keys, an error), the context says `account_data: UNAVAILABLE` and the prompt mandates HOLD, so without user keys every LLM cycle HOLDs. If the clock can't be read, the scheduler tick ends `FAILED` (`market_clock_check_failed`) and P-003 fails closed. Any read error in the binding evaluation means no policy token and no order: an AUTO cycle ends `RECONCILING` (`ORDER_EXECUTION_UNCERTAIN`), and a REQUIRED proposal is parked with its preview `NOT_EVALUATED`. Each scheduler tick refreshes unfinished `broker_orders` from Alpaca (#215).

## LLM providers

- **Choice:** `LLM_PROVIDER` picks the server's provider in `backend/app/llm/factory.py`: `ollama` (default), `anthropic` or `openai`. The model must answer with one bare JSON `DecisionProposal`, checked by `backend/app/agent/tool_validation.py`.
- **Ollama (local):** `POST /api/chat` on `OLLAMA_BASE_URL`; `OLLAMA_MODEL` (default `llama3.1`), `OLLAMA_TEMPERATURE`, `OLLAMA_NUM_CTX`, `OLLAMA_JSON_FORMAT` (sends the `DecisionProposal` schema as `format`), `OLLAMA_TIMEOUT_SECONDS` and `OLLAMA_KEEP_ALIVE_MINUTES` (180 s / 10 min; per-agent overrides in Settings, #203).
- **Anthropic Claude:** `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL`; schema-forced JSON (`backend/app/llm/decision_schema.py`) with an `effort` setting, so the model must support both.
- **OpenAI:** `OPENAI_API_KEY`, `OPENAI_MODEL` (strict `json_schema` output). Supported in code, but out of the tested scope since November 30. Production on Render still ran OpenAI `gpt-4o-mini` on December 1 (#187).
- **Per-user keys (#191):** a user can store their own Claude or OpenAI key (`llm_credentials`, Settings → `POST /accounts/llm`). A cycle uses the agent owner's key with the server's model; without one it uses the server's LLM while `LLM_SERVER_KEY_FALLBACK` is on (default). The cycle records which key it used (USER or SERVER).
- **Failures:** a missing key or SDK, an unknown provider, an auth error, a timeout or a non-2xx answer raises `LLMUnavailableError`: the cycle ends `FAILED` / `LLM_UNAVAILABLE`, and Trigger Now returns 503 with a sanitized message (#160). A rejected user key doesn't fall back to the server's key. Output that isn't valid JSON gets one repair prompt, then `FAILED` / `LLM_OUTPUT_INVALID`. `GET /llm/health?probe=true` checks only the server's LLM.

## PostgreSQL

- Async SQLAlchemy 2 with asyncpg (`backend/app/db/session.py`, `pool_pre_ping`), connected through `DATABASE_URL`. Locally it is Postgres 16 in Docker Compose; in production it is **Supabase** (`docs/deployment.md`). The Supabase connection mode (direct or pooler) is still to be confirmed (#180).
- The schema comes from Alembic: `alembic upgrade head` runs at container start (#231, #122). If a migration fails, the container exits instead of serving on a stale schema.
- Stored Alpaca and AI keys are Fernet-encrypted with `CREDENTIAL_ENCRYPTION_KEY`, which is required; changing it makes the stored keys unreadable.

## Redis

With `SCHEDULER_EXECUTOR=celery` (the default), each scheduled tick goes through Redis (`REDIS_URL`) to a Celery worker, and the tick history lives in Redis. With `SCHEDULER_EXECUTOR=inline` (production on Render, #187) the tick runs in the API process; Redis is then optional, and an empty `REDIS_URL` keeps the tick history in memory.
