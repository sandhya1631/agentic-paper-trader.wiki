# Project Status Update — November 17, 2026

*Mid Sprint 4 · Reporting period: Nov 10 – Nov 17*

## Overall Status: 🟡 YELLOW

Features are moving well, but the production trading run is behind schedule. This week we merged strategy selection, the strategy replay screen, per-cycle token usage, manual-cycle cancellation and a kill-switch fix. Today we also merged in-process scheduling (#184), so the deployed backend can run the agent on a schedule without a paid worker. We missed the readiness gate (Nov 13): orphaned-cycle recovery (#185), the AUTO snapshot fix (#186), the strategy decision (#188) and the runbook (#187) are still open, so the trading run planned for Nov 16 has not started. Our plan is to close these and start the run by Nov 18, which gives four trading days instead of five.

**Update (Nov 18, early morning):** #204 (recovering runs cut off by a restart, #185, and saving the full record of automatic runs, #186) and #205 (an unavailable model returns a 503 and is recorded as `LLM_UNAVAILABLE`, #160) are merged and deployed; production's health, database and model checks pass on that code. Their new behavior hasn't been exercised in production yet. #207 (local-model timeout and keep-alive, #203) and #208 (deployment runbook, smoke-check script and opt-in integration tests, #187 and #100) are awaiting review. Follow-ups #209 to #212 are filed. Still open: #180, #188, #190 and the full production smoke check (#187).

## High Level Overview

This week the remaining backend features were connected to the website. An operator can now choose the agent's strategy in Settings and see which strategy each run used in the decision timeline. They can compare strategies on historical data from the UI, and see how much of the model's context each run used. A manual run can now be cancelled before it validates or places a trade (backend merged, screen in review). The manual-order route now checks the emergency stop before it reads credentials. For production, scheduled runs can now happen inside the API itself, and a GitHub Action keeps the free Render service awake during market hours. What's left before the trading run: recovering runs cut off by a restart, saving the full record of automatic runs, choosing the production strategy, and the deployment runbook.

## Feature Status

| Feature | Started | Design | Dev Complete | Tested | Integrated |
|---|:-:|:-:|:-:|:-:|:-:|
| Strategy Selection in Settings & Timeline (#189) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Strategy Replay Comparison in the UI (#194) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Per-Cycle Token Usage in the Timeline (#195) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Kill Switch Checked Before Credentials (#161) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Manual Cycle Cancellation (backend #192, screen #199) | ✅ | ✅ | ✅ | ✅ | ✅ |
| In-Process Scheduling & Keep-Alive (#184) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Orphaned-Cycle Recovery & AUTO Snapshot (#185, #186) | ✅ | ✅ | ✅ | ✅ (unit/DB tests) | 🟡 deployed; not yet exercised in production |
| Cycle-Lock Check on the Deployed Database (#180) | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| Production Runbook & Smoke Check (#187) | ✅ | ✅ | 🟡 in review (#208) | 🟡 in review (#208) | ⬜ |
| Production Strategy Decision (#188) | ✅ | ✅ | 🟡 partial | ⬜ | ⬜ |
| Production Trading Run (#190) | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| LLM Unavailable Reported as 503 (#160) | ✅ | ✅ | ✅ | ✅ (unit/DB tests) | 🟡 deployed; not yet exercised in production |
| Local-Model Timeout & Keep-Alive in Settings (#203) | ✅ | ✅ | 🟡 in review (#207) | 🟡 in review (#207) | ⬜ (production uses OpenAI) |
| Token Verification, DB Migrations (#123, #122) | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| User-Owned AI Keys (#191) | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| Integration Test Tier (#100) | ✅ | ✅ | 🟡 in review (#208) | 🟡 in review (#208) | ⬜ |
| Final Testing & Documentation (#85) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| **Samruddhi** | Built strategy selection in Settings and the timeline, the strategy replay screen, per-cycle token usage, the kill-switch-before-credentials fix, and the Cancel button for manual runs (in review). | Pick up the production-strategy replay comparison (#188). |
| **Dhruv** | Built manual cycle cancellation (backend) and reviewed the strategy and replay pull requests. | Reviewing the PR's. |
| **Sandhya** | Built in-process scheduling and the keep-alive (#184); reviewed the team's pull requests and the Sprint 4 plan to prioritise production readiness. | Production settings for #184; deployment runbook (#187); cycle-lock check (#180); start the trading run. |
| **Jared** | Fixed the integration-review cards (stored policy token, notional orders, audited manual orders, role checks, restartable schedules, watchlist-driven Settings and Market); wrote the Sprint 4 objectives and cards; live-tested the app and logged Ollama issues. | Merged: restart recovery, AUTO-run audit record, model-outage errors. In review: Ollama timeout/keep-alive, runbook, integration tests. Deployment wiki page. |

## Team Activities

- **Code reviews**: Purpose: check each change before merge. Participants: Dhruv, Samruddhi, Sandhya. Outcome: confirmed the overlap between #193 and #196 was shared commits, not duplicate code, and that the token-usage bar only shows data after the model responds; all merged.

## Changes and Major Decisions

- **Scheduled runs happen inside the API in production.** Reason: Render's free tier has no background workers. Impact: no paid worker needed; Celery stays the default for local runs; without Redis, the scheduler log resets when the API restarts (run records stay in the database).
- **Manual runs can be cancelled.** Reason: a stuck manual run blocked the agent. Impact: a user can stop a manual run before it places a trade; scheduled runs still need #185.
- **Approvals wait for the agent's own runs (#204, merged).** Reason: recovery treats a run whose agent lock is free as abandoned, so an approval must hold that lock while it places its order. Impact: approving while a cycle or sweep is running returns "agent busy"; nothing is sent, the approval stays pending, and the operator retries when the run finishes.
- **Integration tests are opt-in (proposed in #208, in review).** Reason: they need live services and keys, and must not slow down or break the pull-request checks. Impact: they run nightly or on demand only after a repo admin sets `INTEGRATION_ALPACA` / `INTEGRATION_OPENAI`; the paper-order test never runs in CI.
- **The local model stays loaded for 10 minutes by default (proposed in #207, in review).** Reason: Ollama's 5-minute default unloaded the model between sweeps; in a local CPU test the next cycle then timed out at 180 s, while with 10 minutes the first cycle after a 7-minute gap completed in 79 s. Impact: local runs only; production uses OpenAI, where keep-alive doesn't apply.

## Corrections (added December 1, 2026)

- "A manual run can now be cancelled … (backend merged, screen in review)" and Samruddhi's "the Cancel button for manual runs (in review)": the screen, PR #201 (closing #199), merged at 14:15 on Nov 17. These lines were written at 13:17, before it merged, and weren't updated in the page's later edits that day; the feature table already shows it Integrated. Both parts are merged: backend #192 and screen #201.
