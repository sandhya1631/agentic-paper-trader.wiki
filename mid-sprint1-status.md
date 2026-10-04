# Project Status Update — Oct 6, 2026

## Overall Status: 🟡 AMBER

Core infrastructure is built and merged: authentication, database, CI/CD, market data
ingestion, technical indicators, an LLM provider abstraction, and Alpaca broker
integration are all live on `main`. This week we also caught and corrected a gap where
our GitHub milestones were missing Sprint 0 entirely.

Status is Amber rather than Green because: no team member has yet tested the broker
integration against a real, live Alpaca account; the Docker Compose environment (#35)
still has unresolved issues identified in review; and this sprint's core deliverable —
agent reasoning and deterministic safety guardrails — has only just started. None of
these are blocking today, but they carry real risk to Sprint 1's Oct 13 deadline if not
actively tracked.

## Feature Status

| Feature | Started | Design | Dev Complete | Tested | Integrated |
|---|---|---|---|---|---|
| Frontend Setup & UI Scaffold | ✅ | ✅ | ✅ | ✅ | ✅ |
| Backend, DB & Authentication | ✅ | ✅ | ✅ | ✅ | ✅ |
| Encrypted Alpaca Credential Vault | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| CI/CD & Lint Pipeline | ✅ | ✅ | ✅ | ✅ | ✅ |
| Abstracted LLM Client Factory | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market Data Ingestion (OHLCV + Indicators) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Alpaca Broker Integration | ✅ | ✅ | ✅ | 🟡 partial | ✅ |
| Agentic Reasoning & Tool Orchestration | 🟡 in progress | 🟡 in progress | ⬜ | ⬜ | ⬜ |
| Deterministic Safety Guardrails | 🟡 in progress | 🟡 in progress | ⬜ | ⬜ | ⬜ |
| Docker Compose Environment | 🟡 in progress | ✅ | 🟡 partial | ⬜ | ⬜ |
| Operator Dashboard & Observability | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| Sandhya | Merged #46 — Technical Indicator Math (RSI/SMA with Wilder's smoothing) | #26 Tool Schema Definition & Validation |
| Dhruv | Merged #47 (DB schemas/enums/models), #48 (Docker Compose + CI/CD config), #51 (Alpaca broker integration — account/positions/orders endpoints) | #19 Encrypted Alpaca Credential Vault |
| Samruddhi | Merged #37 (FastAPI/Postgres setup), #40 (JWT Auth), #41 (Login/Register UI), #49 (LLM Client Factory), #50 (Market Data/OHLCV fetch); reviewed teammates' PRs #44–#51 | #27 Market State Summarization, #29 Max Capital Allocation Guard |
| Jared | Merged #44 (fixed a password-length crash bug and isolated the test database from the app database), #45 (CI lint pipeline) | #31 Safety Guardrail Test Suite |

## Team Activities

- **Sprint planning session** — Purpose: define Sprint 1 scope and correct a gap where our
  GitHub milestones didn't account for Sprint 0. Participants: full team (async, via
  GitHub). Outcome: renamed/re-dated all milestones (Sprint 0 through Sprint 4 with correct
  due dates), assigned 5 Sprint 1 issues to specific owners, and set up a filtered Sprint 1
  project board view with auto-add workflow confirmed active.
- **Code review cycle (PRs #44–#51)** — Purpose: catch defects before they reach `main`.
  Participants: cross-team PR reviews. Outcome: PR #44 fixed a password-length crash bug
  (#42) and isolated the test suite from the app's real database (#43); later reviews on
  #46/#50/#51 caught an incorrect RSI calculation (flat/halted prices misreported as
  overbought) and a database model wiring bug, both fixed before merge.

## Changes and Major Decisions

- **Schedule correction:** Discovered our GitHub milestones were missing "Sprint 0" and
  didn't match the course's due-date schedule (Sprint 0 due Sept 29, Sprint 1 Oct 13, etc.).
  Renamed Sprint 1→0, 2→1, 3→2, 4→3, created a new Sprint 4, and set correct due dates on
  all five. Impact: sprint tracking now accurately reflects the course calendar; no work
  was lost or reassigned.
- **Process decision:** During PR #51 review, a reviewer initially proposed approving a
  known RSI calculation bug on the assumption a parallel PR would resolve it automatically.
  This was verified to be incorrect (the two PRs touch unrelated code paths) and a real fix
  was required instead. Impact: reinforces that merge approvals require verified fixes, not
  assumptions about other in-flight work.
- **Technical/approach decision:** Chose to test market-data and broker integration code
  against mocked Alpaca API responses rather than blocking development on every team member
  obtaining a live paper-trading account. Impact: unblocked development velocity this
  sprint; live-account verification is deferred to when #19 (Credential Vault), #24
  (Account Polling), and #25 (Order Placement) require real credentials.
