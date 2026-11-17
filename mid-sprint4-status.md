# Project Status Update — November 17, 2026

*Mid Sprint 4 · Reporting period: Nov 10 – Nov 17*

## Overall Status: 🟡 YELLOW

Features are moving well, but the production trading run is behind schedule. This week we merged strategy selection, the strategy replay screen, per-cycle token usage, manual-cycle cancellation and a kill-switch fix. Today we also merged in-process scheduling (#184), so the deployed backend can run the agent on a schedule without a paid worker. We missed the readiness gate (Nov 13): orphaned-cycle recovery (#185), the AUTO snapshot fix (#186), the strategy decision (#188) and the runbook (#187) are still open, so the trading run planned for Nov 16 has not started. Our plan is to close these and start the run by Nov 18, which gives four trading days instead of five.

## High Level Overview

This week the remaining backend features were connected to the website. An operator can now choose the agent's strategy in Settings and see which strategy each run used in the decision timeline. They can compare strategies on historical data from the UI, and see how much of the model's context each run used. A manual run can now be cancelled before it validates or places a trade (backend merged, screen in review). The manual-order route now checks the emergency stop before it reads credentials. For production, scheduled runs can now happen inside the API itself, and a GitHub Action keeps the free Render service awake during market hours. What's left before the trading run: recovering runs cut off by a restart, saving the full record of automatic runs, choosing the production strategy, and the deployment runbook.

## Feature Status

| Feature | Started | Design | Dev Complete | Tested | Integrated |
|---|:-:|:-:|:-:|:-:|:-:|
| Strategy Selection in Settings & Timeline (#189) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Strategy Replay Comparison in the UI (#194) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Per-Cycle Token Usage in the Timeline (#195) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Kill Switch Checked Before Credentials (#161) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Manual Cycle Cancellation (backend #192, screen #199) | ✅ | ✅ | ✅ | ✅ | 🟡 partial |
| In-Process Scheduling & Keep-Alive (#184) | ✅ | ✅ | ✅ | ✅ | 🟡 partial |
| Orphaned-Cycle Recovery, AUTO Snapshot, Cycle-Lock Check (#185, #186, #180) | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| Production Runbook & Smoke Check (#187) | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| Production Strategy Decision (#188) | ✅ | ✅ | 🟡 partial | ⬜ | ⬜ |
| Production Trading Run (#190) | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| Token Verification, LLM 503, DB Migrations (#123, #160, #122) | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| User-Owned AI Keys (#191) | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| Final Testing & Documentation (#100, #85) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| **Samruddhi** | Built strategy selection in Settings and the timeline, the strategy replay screen, per-cycle token usage, the kill-switch-before-credentials fix, and the Cancel button for manual runs (in review). | Fix LLM-unavailable status code (#160); pick up the production-strategy replay comparison (#188). |
| **Dhruv** | Built manual cycle cancellation (backend) and reviewed the strategy and replay pull requests. | TODO |
| **Sandhya** | Built in-process scheduling and the keep-alive (#184); reviewed the team's pull requests and the Sprint 4 plan to prioritise production readiness. | Production settings for #184; deployment runbook (#187); cycle-lock check (#180); start the trading run. |
| **Jared** |  |  |

## Team Activities

- **Code reviews**: Purpose: check each change before merge. Participants: Dhruv, Samruddhi, Sandhya. Outcome: confirmed the overlap between #193 and #196 was shared commits, not duplicate code, and that the token-usage bar only shows data after the model responds; all merged.

## Changes and Major Decisions

- **Scheduled runs happen inside the API in production.** Reason: Render's free tier has no background workers. Impact: no paid worker needed; Celery stays the default for local runs; without Redis, the scheduler log resets when the API restarts (run records stay in the database).
- **Manual runs can be cancelled.** Reason: a stuck manual run blocked the agent. Impact: a user can stop a manual run before it places a trade; scheduled runs still need #185.
