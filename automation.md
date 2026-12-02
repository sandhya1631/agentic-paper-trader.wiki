# Automation

This page describes how automation is applied across the project — both in the software
we're building and in our own development workflow. It describes the automation as built
(December 2026); section 3 lists what is still planned.

## 1. Automation *within* the solution (product-level)

The core of this product is autonomous decision-making, so automation isn't a side
feature — it's the point:

- **Scheduled agent execution** — **APScheduler** (running inside the API process) triggers
  the full pipeline (Context Assembler → Math Engine → Reasoning Orchestrator → Risk &
  Execution Engine) automatically on each agent's schedule (every 15 minutes by default)
  during US market hours, evaluating each symbol in the agent's watchlist. Locally and in
  Docker Compose the cycle is queued on **Redis** and a **Celery worker** runs it; for
  production, which has no worker, we chose to run it in the API process itself
  (`SCHEDULER_EXECUTOR=inline`, #184). A Postgres advisory lock keeps one agent's cycles from
  overlapping, and cycles cut off by a restart are recovered automatically (#185); one cut off
  while placing an order is reconciled against Alpaca after 10 minutes (#211). No human
  kicks off a scheduled cycle (though an operator can trigger one on demand or cancel a running
  manual cycle, any owner can pause their own scheduler, and an admin can halt all order
  dispatch with the kill switch).

  ![Schedule running every 15 minutes](https://github.com/user-attachments/assets/61f47861-149c-485d-9f47-5f83ba49a50c)
  *No person starts a scheduled cycle: on Dec 1, 2026 the 9:36 AM tick ran on its own ([see it run](../wiki)).*

- **Order reconciliation** — every scheduler tick refreshes the agents' unfinished orders from
  Alpaca (fills, cancels), even while the kill switch is on or the market is closed (#215).
- **Deterministic indicator computation** — RSI-14, SMA-20/50, MACD, ATR-14, relative volume
  and the trend regime are computed automatically from fetched price bars every cycle, with no
  manual recalculation.
- **Automated safety enforcement** — every LLM-proposed decision is automatically checked
  against hardcoded rules (max 10% of equity per symbol, cash reserve, trading hours, data
  freshness, daily loss/order limits, kill switch) before anything reaches Alpaca. The LLM has
  no way around this check. The only path that skips the policies is the operator's clearly
  labeled manual order ticket, a human override that the kill switch still blocks.

  ![P-012 FAIL in the policy table](https://github.com/user-attachments/assets/cb19480a-8abb-4713-b0b8-a854eba9362f)
  *Every proposal is checked by the same fixed rules. Here the daily order cap stops a BUY (Dec 1, 2026).*

- **Automated audit logging** — every decision (approved or blocked) is written to
  PostgreSQL automatically as part of the pipeline, with no manual logging step. Kill-switch
  changes (global halts and per-user scheduler pauses) and agent-configuration changes are
  logged the same way.

  ![Audit trail: context usage and every policy result for BUY 10 GOOGL](https://github.com/user-attachments/assets/1b232887-172d-48c4-b2f2-b6dc3a93468b)
  *Every cycle stores its strategy, rationale, prompt, raw output, market snapshot, token use, policy results and broker outcome.*

## 2. Automation of our development workflow

- **Continuous Integration — GitHub Actions**
  On every pull request to `main` and every push to `main`, CI runs backend Ruff lint, mypy type-checking, the
  Alembic migrations on a fresh database plus `alembic check` (models and migrations must match), and the
  PyTest suite with coverage — plus the frontend ESLint, type-check, Vitest coverage and
  production build — including targeted tests for the safety-guardrail logic (the highest-risk
  code in the system). This gives fast feedback before code merges to main.
- **Containerized builds — Docker Compose**
  All services (frontend, backend/API, Celery worker, PostgreSQL, Redis) are defined in a
  single `docker-compose.yml` (the Ollama model runs on the host), so any team member — or a grader — can bring up the full
  system with one command, without manually installing or configuring dependencies.
- **Environment consistency**
  Environment variables (API keys, DB connection strings) are managed via a `.env` file
  pattern, kept out of version control, so automated builds behave identically across
  machines.
- **Continuous Deployment — GitHub Actions + hosting**
  A CD workflow builds and pushes the backend and frontend Docker images to the GitHub
  Container Registry (GHCR) on merge to `main`; no deployment uses these images. Separately,
  Render (backend) and Vercel (frontend) each build and deploy `main` automatically on every
  merge, and the database runs on Supabase.
- **Database migrations — Alembic**
  Schema changes are Alembic migrations (#122). The container entrypoint runs
  `alembic upgrade head` before the API or worker starts, so every Render deploy applies them,
  and CI applies them to a fresh database and runs `alembic check`. Follow-ups: #234.
- **Integration tests (opt-in) — GitHub Actions**
  `integration.yml` runs the live-service tier (Alpaca paper, a live LLM, a full agent cycle)
  on demand, or nightly when a repository variable opts a service in (#100, PR #208). Its only
  LLM opt-in is OpenAI, which is out of scope, so the Claude cases and the paper-order round
  trip run locally (`docs/integration-tests.md`); they passed on Nov 30.
- **Keep-alive — GitHub Actions**
  `keep-alive.yml` pings the production API's `/health` every 10 minutes on weekdays during US
  market hours, so Render's free instance doesn't fall asleep and skip scheduled cycles. GitHub
  runs scheduled workflows on a best-effort basis, so runs can be delayed or skipped.
- **Test-coverage reporting**
  Coverage is measured in CI for both backend (pytest-cov) and frontend (Vitest), so we can
  track how well the safety-critical paths are tested over time.

## 3. Planned but not yet implemented

- **Coverage threshold gate** — coverage is already measured; enforcing a `fail_under`
  threshold in CI is planned once a baseline is agreed.

## Why this approach

Given the risk profile of this project (an LLM initiating real API calls, even in a paper
environment), we prioritized automating the *safety and audit* path first — that's where a
manual step could introduce human error, and it's also the code with the highest
consequences if it silently breaks. Build and test automation came first; deployment
automation (CD to GHCR, plus Render/Vercel hosting) followed once the core pipeline was stable.