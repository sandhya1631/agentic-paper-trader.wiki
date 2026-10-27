# Project Status Update — October 27, 2026

*End of Sprint 2 · Reporting period: Oct 20 – Oct 27*

## Overall Status: 🟢 GREEN

All 16 Sprint 2 stories are done. The agent now runs end to end in the backend: scheduled cycles, risk checks, daily limits, human approval, and order submission with recovery. Two small PRs are still in review (a market-data fix and extra approval tests).

Sprint 3 focuses on the user-facing parts: dashboard, approvals screen, decision timeline, and the end-to-end demo.

## Feature Status

| Feature | Started | Design | Dev Complete | Tested | Integrated |
|---|:-:|:-:|:-:|:-:|:-:|
| Frontend, Backend, DB & Authentication | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market Data, Broker & Credential Vault | ✅ | ✅ | ✅ | ✅ | ✅ |
| Agent Cycle (proposals, prompts, invalid-output handling) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Risk Policies, Daily Limits & Kill Switch | ✅ | ✅ | ✅ | ✅ | ✅ |
| Order Submission & Status Recovery | ✅ | ✅ | ✅ | ✅ | ✅ |
| Scheduled Cycles (Celery + Redis) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Human Approval Workflow (backend) | ✅ | ✅ | ✅ | 🟡 partial | ✅ |
| Cloud Deployment (Render / Vercel) | ✅ | ✅ | ✅ | ✅ | ✅ |
| CI Quality Tools (coverage, lint, type checks) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Approvals Screen (frontend) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Dashboard & Decision Timeline | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| **Samruddhi** | Finished order-ID safety, Celery/Redis scheduling, and constants cleanup. Opened a market-data fix and approval tests (in review). | Cycle history endpoint; decision timeline. |
| **Dhruv** | Finished scheduled cycles (approvals, kill switch) and backend documentation. | Save policy results for every cycle; illegal-order test suite. |
| **Sandhya** | Finished daily-limit checks, invalid-LLM handling (no guessed trades), and policy results on pending approvals. | Approvals screen; dashboard summary; trigger and kill-switch controls. |
| **Jared** | Finished four CI quality tools: test coverage, Ruff, ESLint, and mypy with pre-commit. |

## Team Activities

- **Code review of daily limits, scheduler, and approval changes**: Purpose: check before merge. Participants: Dhruv, Samruddhi, Sandhya. Outcome: all merged after review.
- **Sprint 3 story preparation**: Purpose: define the next stories with acceptance criteria. Participants: Jared (wrote them), whole team (assigned). Outcome: Sprint 3 stories and owners set.

## Changes and Major Decisions

- **Invalid LLM output now ends the cycle as FAILED.** Reason: the system must never guess a trade. Impact: bad output cannot reach approval or the broker.
- **Daily limits use the US/Eastern trading day, and the order cap is a setting (default 10).** Reason: limits should reset with the market day. Impact: more accurate daily counts.
- **Scheduled cycles run through Celery and Redis.** Reason: reliable background runs. Impact: the scheduler runs in Docker; cloud hosting keeps it off because workers need a paid plan.
- **Pending approvals now show policy results and a configurable expiry.** Reason: operators should see why a trade is safe or not. Impact: clearer approval decisions.