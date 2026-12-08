# Testing Plans

*Written December 1, 2026 from `main` @ `8ab332e`. Results are on [Testing Results](../wiki/testing-results).*

The project succeeds if the agent loop is reliable and the guardrails and audit trail hold, not if it makes money. So most tests check that an unsafe or malformed decision never reaches the broker.

## 1. Backend tests (pytest)

- `backend/tests/` runs on a **real PostgreSQL** test database: `<db>_test`, or `TEST_DATABASE_URL`. The fixtures drop and recreate every table for each test, so never point them at a real database, and run one pytest at a time per test database. API tests go through an httpx client on the FastAPI app, so auth and role checks run. Alpaca and the LLM are faked.
- Key suites:
  - `tests/test_illegal_orders.py` (#78) drives each illegal-order category through the real `evaluate_and_submit_cycle_trade` and the real broker gateway: allocation, cash, market hours, stale data, duplicates, daily limits, the kill switch and a symbol outside the watchlist. It asserts **zero** calls to `client.submit_order`; a positive control shows a legal order does reach it.
  - `tests/test_policies.py`: an allowed BUY and SELL, and a denial for each policy (P-005, the watchlist, is tested in `test_illegal_orders.py` and `test_cycle_approval.py`).
  - `tests/test_migrations.py` (#122) runs `alembic upgrade head` on its own throwaway databases: from empty, on one built by the old `create_all`, and on an older one with missing tables. Each result must match the models.
  - Others cover the orchestrator, approvals, the scheduler, cycle recovery, policy-token verification (#123), the LLM providers and user keys, the paper-URL guard and the credential vault.
- Run from `backend/`: `pytest tests -m "not integration"`. Locally, `.pre-commit-config.yaml` adds Ruff and mypy hooks (#99).

## 2. Frontend tests (Vitest)

`frontend/` uses Vitest 3: logic in `src/lib/` and components in `src/components/` (jsdom, with the `lib/*-api` wrappers mocked). CI also runs ESLint (`npm run lint`), TypeScript (`npm run typecheck`) and `npm run build`. Run `npm run test:coverage`.

## 3. GitHub Actions (`.github/workflows/`)

| Workflow | Runs on | What it does |
|---|---|---|
| `ci.yml` (CI Pipeline) | Pull requests and pushes to `main` | **Backend CI (Tests & Lint):** Python 3.11 with a Postgres 16 service; `alembic upgrade head` and `alembic check`; then `pytest tests/ -m "not integration"` with coverage. **Frontend CI (Typecheck & Build):** Node 20; ESLint, `tsc`, Vitest with coverage, `next build` |
| `lint.yml` (Lint) | Pull requests and pushes to `main` | **Ruff (Python lint):** `ruff check app tests`. **mypy (Python type check)** |
| `integration.yml` (Integration Tests) | Manual, and nightly at 06:30 UTC Tue–Sat | `pytest tests -m integration -rs -v`, opt-in (section 4) |
| `cd.yml` (CD Pipeline) | Pushes to `main` | Not a test: builds and pushes the backend and frontend Docker images to GHCR |
| `keep-alive.yml` | Every 10 min, 13:00–21:59 UTC on weekdays, and manual | Not a test: pings production `GET /health` so Render's free tier stays awake for scheduled ticks |

A pull request can merge into `main` only when **Backend CI (Tests & Lint)**, **Ruff (Python lint)** and **Frontend CI (Typecheck & Build)** pass on a branch that is up to date with `main`. GitHub enforces this with the repository ruleset **"Protect main."** (Settings → Rules → Rulesets; it is a ruleset, not a classic branch-protection rule, so Settings → Branches lists none). The ruleset also requires a pull request and blocks force-pushes and deleting `main`, and nobody can bypass it. It requires 0 approving reviews: a teammate's review before merging is the team's practice, not a GitHub rule. mypy runs but isn't required.

## 4. Live integration tier (opt-in, #100)

`backend/tests/integration/`, described in `docs/integration-tests.md`. Each test needs the `integration` marker **and** its own flag, or it skips and names the flag:

- `test_live_alpaca.py`: read-only paper account, clock, positions, open orders and latest IEX bars (`ALPACA_INTEGRATION=1`).
- `test_live_llm.py`: one real call per provider returns a valid `DecisionProposal` (`OLLAMA_INTEGRATION`, `ANTHROPIC_INTEGRATION`, `OPENAI_INTEGRATION`).
- `test_live_cycle.py`: a full `run_agent_cycle` with real bars, the real paper account and the configured LLM, in OBSERVE_ONLY mode, so nothing is submitted.
- `test_live_order_roundtrip.py`: places a 1-share limit BUY at half the price through the real gateway, resubmits it to check dedup, then cancels and reconciles it (`ALPACA_INTEGRATION_ORDERS=1`). Never run in CI; ask the team first.

`integration.yml` opts in only **Alpaca** and **OpenAI**, through the repository variables `INTEGRATION_ALPACA` and `INTEGRATION_OPENAI`. It has no switch for Claude and no Ollama, so the Claude tests run only by hand from `backend/`. With neither variable set, the nightly run is skipped.

## 5. Manual end-to-end checks

- **Post-deploy smoke check** (#187, `docs/deployment.md`): from `backend/`, `python scripts/smoke_check.py --base-url https://agentic-paper-trader.onrender.com --expect-env production`. It makes three read-only GETs: `/health`, `/health/db` and `/llm/health?probe=true`.
- **Business-day run:** one full trading day on December 1, 2026, with scheduled sweeps every 15 minutes and every sweep filmed. See [Business-Day Run Results](../wiki/Business-Day-Run-Results).
- **Demo without keys:** `backend/scripts/demo_pending_approval.py` parks a scripted BUY for a REQUIRED-mode agent (`docs/demo-runbook.md`).
