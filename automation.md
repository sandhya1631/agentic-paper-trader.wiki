# Automation

This page describes how automation is applied across the project — both in the software
we're building and in our own development workflow. These are our initial plans for the
semester; they are expected to evolve as we learn more.

## 1. Automation *within* the solution (product-level)

The core of this product is autonomous decision-making, so automation isn't a side
feature — it's the point:

- **Scheduled agent execution** — **Celery Beat** triggers the full pipeline (Context
  Assembler → Math Engine → Reasoning Orchestrator → Risk & Execution Engine) automatically
  every 15 minutes during US market hours; a **Celery worker** backed by **Redis** runs the
  cycle tasks. No human kicks off a scheduled cycle (though an operator can trigger one on
  demand or halt all order dispatch with the kill switch).
- **Deterministic indicator computation** — RSI-14 and SMA-20/50 are computed automatically
  from fetched price bars every cycle, with no manual recalculation.
- **Automated safety enforcement** — every LLM-proposed decision is automatically checked
  against hardcoded rules (max 10% capital exposure, trading-hours restriction) before
  anything reaches Alpaca. This check runs unconditionally, with no manual override path.
- **Automated audit logging** — every decision (approved or blocked) is written to
  PostgreSQL automatically as part of the pipeline, with no manual logging step.

## 2. Automation of our development workflow

- **Continuous Integration — GitHub Actions**
  On every push and pull request, CI runs backend Ruff lint, mypy type-checking, and the
  PyTest suite with coverage — plus the frontend ESLint, type-check, Vitest coverage and
  production build — including targeted tests for the safety-guardrail logic (the highest-risk
  code in the system). This gives fast feedback before code merges to main.
- **Containerized builds — Docker Compose**
  All services (frontend, backend/API, Celery worker, PostgreSQL, Redis, Ollama) are defined
  in a single `docker-compose.yml`, so any team member — or a grader — can bring up the full
  system with one command, without manually installing or configuring dependencies.
- **Environment consistency**
  Environment variables (API keys, DB connection strings) are managed via a `.env` file
  pattern, kept out of version control, so automated builds behave identically across
  machines.
- **Continuous Deployment — GitHub Actions + hosting**
  A CD workflow builds and pushes the backend and frontend Docker images to the GitHub
  Container Registry (GHCR) on merge to `main`. The deployed stack runs in the cloud —
  backend on Render, frontend on Vercel, database on Supabase.
- **Test-coverage reporting**
  Coverage is measured in CI for both backend (pytest-cov) and frontend (Vitest), so we can
  track how well the safety-critical paths are tested over time.

## 3. Planned but not yet implemented

- **Integration-test automation in CI** — we plan to expand integration-test coverage beyond
  the single live-service test and add an opt-in integration job in CI (#100).
- **Coverage threshold gate** — coverage is already measured; enforcing a `fail_under`
  threshold in CI is planned once a baseline is agreed.
- **Database migrations in CI/CD** — Alembic migrations are planned (#122) and will run as a
  deploy step; today the schema is created/patched on startup.

## Why this approach

Given the risk profile of this project (an LLM initiating real API calls, even in a paper
environment), we prioritized automating the *safety and audit* path first — that's where a
manual step could introduce human error, and it's also the code with the highest
consequences if it silently breaks. Build and test automation came first; deployment
automation (CD to GHCR, plus Render/Vercel hosting) followed once the core pipeline was stable.