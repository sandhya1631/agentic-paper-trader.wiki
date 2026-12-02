# Project Status Update — October 27, 2026

*End of Sprint 2 · Reporting period: Oct 20 – Oct 27*

## Overall Status: 🟢 GREEN

All 18 Sprint 2 stories are done — including two backend foundations pulled into this sprint: the paginated cycle-list API (#119) and per-cycle policy persistence (#121). The agent now runs end to end in the backend: scheduled cycles, risk checks, daily limits, human approval, and order submission with recovery. A few small PRs are still in review (a market-data fix and extra approval tests).

Sprint 3 focuses on the user-facing parts: dashboard, approvals screen, decision timeline, and the end-to-end demo.

## High Level Overview

This sprint we turned the agent from something that only suggests a trade into something that can safely place one. Our safety checks now run on every decision, so a proposed trade is tested against all of our rules before it can ever reach the broker. We built the part that actually sends an approved order, and if a request times out the system checks whether the order already went through instead of sending it again, which prevents duplicates. The agent now runs itself on a timer during market hours, and bad output from the model stops the run instead of guessing a trade. We added an emergency stop that halts all trading instantly, limits on how much can be lost and how many orders can run in a day, and a review step where a person can approve or reject a trade before it is sent. We also cleaned up the code, strengthened our automated checks, and put the website online. By the end of the sprint the whole trading process works from start to finish behind the scenes. Next sprint we build the screens that let a person see and control it.

## Feature Status

| Feature | Started | Design | Dev Complete | Tested | Integrated |
|---|:-:|:-:|:-:|:-:|:-:|
| Frontend, Backend, DB & Authentication | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market Data, Broker & Credential Vault | ✅ | ✅ | ✅ | ✅ | ✅ |
| Agent Cycle (proposals, prompts, invalid-output handling) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Risk Policies, Daily Limits & Kill Switch | ✅ | ✅ | ✅ | ✅ | ✅ |
| Order Submission & Status Recovery | ✅ | ✅ | ✅ | ✅ | ✅ |
| Scheduled Cycles (Celery + Redis) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Human Approval Workflow (backend) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cloud Deployment (Render / Vercel) | ✅ | ✅ | ✅ | ✅ | ✅ |
| CI Quality Tools (coverage, lint, type checks) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cycle-List API & Per-Cycle Policy Persistence (#119, #121) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Approvals Screen (frontend) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Dashboard & Decision Timeline | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| **Samruddhi** | Finished order-ID safety, Celery/Redis scheduling, and constants cleanup. Opened a market-data fix and approval tests (in review). | Cycle history endpoint; decision timeline. |
| **Dhruv** | Finished scheduled cycles (approvals, kill switch) and backend documentation. | Save policy results for every cycle; illegal-order test suite. |
| **Sandhya** | Finished daily-limit checks, invalid-LLM handling (no guessed trades), and policy results on pending approvals. | Approvals screen; dashboard summary; trigger and kill-switch controls. |
| **Jared** | Finished four CI quality tools: test coverage, Ruff, ESLint, and mypy with pre-commit. | Built the paginated cycle-list endpoint and per-cycle policy persistence, with full tests. |

## Team Activities

- **Code review of daily limits, scheduler, and approval changes**: Purpose: check before merge. Participants: Dhruv, Samruddhi, Sandhya. Outcome: all merged after review.
- **Sprint 3 story preparation**: Purpose: define the next stories with acceptance criteria. Participants: Jared (wrote them), whole team (assigned). Outcome: Sprint 3 stories and owners set.

## Changes and Major Decisions

- **Invalid LLM output now ends the cycle as FAILED.** Reason: the system must never guess a trade. Impact: bad output cannot reach approval or the broker.
- **Daily limits use the US/Eastern trading day, and the order cap is a setting (default 10).** Reason: limits should reset with the market day. Impact: more accurate daily counts.
- **Scheduled cycles run through Celery and Redis.** Reason: reliable background runs. Impact: the scheduler runs in Docker; cloud hosting keeps it off because workers need a paid plan.
- **Pending approvals now show policy results and a configurable expiry.** Reason: operators should see why a trade is safe or not. Impact: clearer approval decisions.

## Corrections (added December 1, 2026)

- "All 18 Sprint 2 stories are done", with the #119/#121 row ✅ in every column: #119 and #121 were moved into Sprint 2 at 23:35–23:36 on Oct 27, the same minute their PRs #128 and #129 were opened, and both PRs merged on Nov 1. When this text was added (23:43 on Oct 27), 16 of the 18 were done, the #119/#121 row was in review rather than Integrated, and the work in Jared's *This Week* ("Built the paginated cycle-list endpoint and per-cycle policy persistence") was in those two open PRs. Also, of "a few small PRs still in review", the extra approval tests (PR #127) had already merged at 14:57 on Oct 27.
- Dhruv's *This Week* "Save policy results for every cycle" is the same work as Jared's per-cycle policy persistence (#121): #121 was reassigned from Dhruv to Jared at 22:52 on Oct 27, and Jared opened PR #129 for it. Dhruv's remaining item was the illegal-order test suite (#78).
