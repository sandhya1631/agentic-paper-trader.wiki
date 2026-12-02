# Project Status Update — November 10, 2026

*End of Sprint 3 · Reporting period: Oct 27 – Nov 10*

## Overall Status: 🟢 GREEN

The Sprint 3 goal is met: the application now works end to end through the website. A person can sign in, see market data and charts, run the agent, review a proposed trade with the safety checks shown, approve or reject it, and see the result in the audit trail. All 10 planned Sprint 3 stories are done, plus 12 additional stories added after testing. 22 of the 32 cards in the Sprint 3 milestone are closed. The 10 that remain open are bug and follow-up cards found by our own testing, and they carry into Sprint 4.

## High Level Overview

Since the mid-sprint report the agent became much more capable and much safer. It now sees the real account (cash, positions, open orders, and whether the market is open) instead of made-up numbers, and if the account cannot be read it holds instead of guessing. It evaluates every stock in its watchlist each run, and the watchlist, approval mode and run interval can now be changed from the Settings page. We fixed the old-price problem, so safety checks no longer block every trade for stale data. An agent can only run one cycle at a time, which prevents duplicate orders. The agent can use a local model, OpenAI or Claude, chosen by configuration. On the user side we added password reset, a kill switch history screen, and a searchable audit trail. Protected actions such as approving a trade or placing a manual order now require the operator or admin role.

Our own testing and an integration review of the merged work found ten more issues, for example one type of order that can stall the agent, and a signed token that should not be stored. They are logged as cards and scheduled for Sprint 4.

## Feature Status

| Feature | Started | Design | Dev Complete | Tested | Integrated |
|---|:-:|:-:|:-:|:-:|:-:|
| Frontend, Backend, DB & Authentication | ✅ | ✅ | ✅ | ✅ | ✅ |
| Password Reset (forgot / reset password) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Role-Based Access (operator / admin / viewer) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market Data, Broker & Credential Vault | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market-Data Freshness Fix (newest prices) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Agent Cycle, Scheduling & Order Submission | ✅ | ✅ | ✅ | ✅ | ✅ |
| Full-Watchlist Evaluation (every stock each run) | ✅ | ✅ | ✅ | ✅ | ✅ |
| One Cycle at a Time per Agent (no overlap) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Risk Policies, Daily Limits & Illegal-Order Tests | ✅ | ✅ | ✅ | ✅ | ✅ |
| Kill Switch (reason, audit log, history screen) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Real Account Data in the Agent's Context | ✅ | ✅ | ✅ | ✅ | ✅ |
| LLM Providers (local, OpenAI, Claude) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Agent Configuration (stocks, approval mode, interval) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Approvals Screen (policy evidence, approve / reject) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Dashboard, Positions & Open Orders | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market Charts & Data-Freshness Indicator | ✅ | ✅ | ✅ | ✅ | ✅ |
| Decision Timeline & Policy Evidence | ✅ | ✅ | ✅ | ✅ | ✅ |
| Audit Trail Search & Filter | ✅ | ✅ | ✅ | ✅ | ✅ |
| Live Operation: Scheduler Log, AI Health, Auto-Refresh | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cloud Deployment (Render / Vercel) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Fixes from Testing (10 open cards: security, reliability, usability) | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| Richer Market Data & Strategy Choice for the Agent | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| Database Migrations, Token Verification, Final Testing & Docs | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| **Samruddhi** | Built password reset (backend and screens), the kill switch history screen, and the searchable audit trail. | Fix cards from the integration review (for example orders that stall the agent); final testing and documentation. |
| **Dhruv** | Built account snapshots and role-based access; improved how the agent's context and prompt are built for the local model. | Remaining optimization work; final testing and documentation. |
| **Sandhya** | Finished the kill switch reason and audit trail; added real account data and market status to the agent's context; reviewed most of the team's pull requests. | Richer indicators and prompt improvements for the agent; fixes to Settings and Dashboard behavior; end-to-end testing. |
| **Jared** | Fixed stale market data; made the agent evaluate the whole watchlist; added the Claude provider; built agent configuration and the one-cycle-at-a-time lock; ran the integration review and merged the final pull requests. | Fix cards from the integration review (security and reliability); demo preparation. |

## Team Activities

- **Live test of the running application (Nov 4)**: Purpose: find bugs by using the app like an operator. Participants: Jared, with the team. Outcome: issues logged as cards (#160 to #165).
- **Code reviews**: Purpose: check every change before it reaches main. Participants: Samruddhi, Sandhya, Dhruv, Jared. Outcome: all Sprint 3 pull requests reviewed and merged.
- **Integration review (Nov 9)**: Purpose: check that the last four pull requests work together. Participants: Jared, with the team. Outcome: all merged; six follow-up cards (#175 to #180) added.

## Changes and Major Decisions

- **The agent no longer guesses account numbers.** Reason: invented cash and "no positions" made selling impossible and put fake figures in its reasoning. Impact: it uses the real account, and holds when the account can't be read.
- **One cycle at a time per agent.** Reason: a manual run and a scheduled run could place the same order twice. Impact: duplicate orders are prevented.
- **Role-based access.** Reason: read-only users should not approve trades or place orders. Impact: approve, reject and manual orders need the operator or admin role.
- **The agent works across the whole watchlist.** Reason: it was mostly deciding on one stock. Impact: every stock is evaluated each run, with the safety checks applied per stock.
- **Open issues carried into Sprint 4.** Reason: found by our own testing and review. Impact: ten fix cards are the first Sprint 4 priority.

## Corrections (added December 1, 2026)

- "Reporting period: Oct 27 – Nov 10": this overlaps mid-sprint3-status (Oct 27 – Nov 3), and the overview starts "Since the mid-sprint report". The period this page covers is Nov 3 – Nov 10.
- "All 10 planned Sprint 3 stories are done, plus 12 additional stories": all 10 planned stories are done, but two of them (#119, #121) moved to the Sprint 2 milestone on Oct 27. So the 22 closed cards in the Sprint 3 milestone are 8 planned stories and 14 added during the sprint (#33, #138, #139, #141, #142, #143, #150, #151, #153, #154, #156, #166, #169, #172), not 12.
- "found ten more issues … scheduled for Sprint 4" and "ten fix cards are the first Sprint 4 priority": Team Activities lists twelve cards (#160–#165, #175–#180). #160 and #161 were already in the Sprint 4 milestone (since Nov 4); the other ten were open in the Sprint 3 milestone. That afternoon, after this page was written (13:49), PRs #181–#183 (merged 14:15–14:55) fixed nine of them (#162–#165, #175–#179), which closed in Sprint 3; only #180 moved to Sprint 4 (22:30 on Nov 10).
- Dhruv's *Last Week*, "improved how the agent's context and prompt are built for the local model": that is PR #174, which merged at 15:55 on Nov 10, two hours after this page was written. It was still in review, as the row "Richer Market Data & Strategy Choice for the Agent" (Dev Complete ⬜) shows.