# Project Status Update — November 3, 2026

*Mid Sprint 3 · Reporting period: Oct 27 – Nov 3*

> **Update (Nov 3, evening), added after this report was written:** The market-data freshness fix (#151) has been merged, so trades are no longer blocked by old prices. Also merged: full-watchlist evaluation (#153), so the agent now decides on every stock in its watchlist instead of mostly AAPL, and the account-snapshot work (#150). Two follow-up stories were added: a Claude LLM provider (#154) and hardening of the watchlist sweep (#156). Sprint 3 milestone: 15 of 19 issues are closed. Still open: agent configuration (#141, #138), #154 and #156.

## Overall Status: 🟢 GREEN

11 of our 13 Sprint 3 stories are done. The app is now usable from the browser: a person can sign in, see the account, positions and market charts, run the agent, approve or reject trades with the safety checks shown, and review every decision. What's left is letting users choose their own stocks and approval mode (agent configuration), and one known data issue: the market-data feed is returning old prices, so the "fresh data" safety rule denies trades. The fix is identified (ask for the newest data first) and is our top priority.

## High Level Overview

This week the project went from a working engine to a working application. The website now has a live dashboard (account value, cash, profit and loss, positions, open orders, recent runs), price charts with moving-average and momentum lines, and a clear indicator of whether the data is fresh. We added the approvals screen, where a person reviews each proposed trade, sees which safety rules passed or failed, and approves or rejects it, and a decision timeline that explains why each trade was allowed or blocked. The settings page lets a user connect their paper account, run the agent on demand, schedule it, and use the emergency stop. The emergency stop now requires a written reason, and every change to it is recorded. We also added live refreshing, a scheduler activity panel, an AI health indicator, and a clearly labeled manual override for demos. Behind the scenes we added a test suite that proves illegal orders never reach the broker, saved the full policy result for every run, and wrote setup documentation. We found that the market-data feed returns old prices, which makes the safety checks block trades. Fixing that, and adding user-selectable stocks, are next.

## Feature Status

| Feature | Started | Design | Dev Complete | Tested | Integrated |
|---|:-:|:-:|:-:|:-:|:-:|
| Frontend, Backend, DB & Authentication | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market Data, Broker & Credential Vault | ✅ | ✅ | ✅ | ✅ | ✅ |
| Agent Cycle, Scheduling & Order Submission | ✅ | ✅ | ✅ | ✅ | ✅ |
| Risk Policies & Daily Limits | ✅ | ✅ | ✅ | ✅ | ✅ |
| Kill Switch (reason required, audit log) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Approvals Screen (policy evidence, approve/reject) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Dashboard, Positions & Open Orders | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market Charts & Data-Freshness Indicator | ✅ | ✅ | ✅ | ✅ | ✅ |
| Decision Timeline & Policy Evidence | ✅ | ✅ | ✅ | ✅ | ✅ |
| Settings: Account, Trigger Now, Scheduler | ✅ | ✅ | ✅ | ✅ | ✅ |
| Live Operation: Scheduler Log, AI Health, Auto-Refresh | ✅ | ✅ | ✅ | ✅ | ✅ |
| Illegal-Order Test Suite | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cloud Deployment (Render / Vercel) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market-Data Freshness Fix (newest bars first) | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| Agent Configuration (stocks, approval mode) | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |

## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| **Samruddhi** | Finished the illegal-order test suite, approval safety tests, a market-data lookback change, and the endpoint that shares backend constants with the frontend. | Agent configuration API; market-data freshness fix. |
| **Dhruv** | Finished backend documentation and local Ollama setup; opened account-snapshot storage (in review). | Agent configuration API; reviews. |
| **Sandhya** | Finished the approvals screen, the test-approval demo script, and the kill switch reason and audit trail (screen and backend). | Agent configuration screen; market-data freshness fix; end-to-end testing. |
| **Jared** | Finished the dashboard and positions, decision timeline, settings controls, end-to-end workflow, market charts, and live-operation screens. | Agent configuration screen; demo preparation. |

## Team Activities

- **Code review of the frontend pull requests**: Purpose: check each screen before merge. Participants: Dhruv, Samruddhi, Sandhya. Outcome: merged after review.
- **Backend endpoint testing**: Purpose: confirm every endpoint works with screenshots; test the approval flow with a scripted trade. Participants: Samruddhi, Dhruv, Sandhya. Outcome: broker, cycle and scheduler endpoints verified; approve and reject tested.

## Changes and Major Decisions

- **The emergency stop now needs a written reason, and every change is logged.** Reason: accountability. Impact: admins see who stopped trading, when and why.
- **Screens refresh on their own, with a clearly labeled manual override.** Reason: operators need to see and step in during demos. Impact: the override skips the risk checks (the emergency stop still blocks it) and asks for confirmation.
- **The frontend gets its status names from the backend.** Reason: avoid hardcoded copies going stale. Impact: renames need no frontend change.
- **Market-data fix prioritised.** Reason: old prices make the freshness rule deny trades. Impact: demos run in market hours until it is fixed.

## Corrections (added December 1, 2026)

- "11 of our 13 Sprint 3 stories are done": when this report was written (12:54 on Nov 3), the Sprint 3 milestone held 14 issues and 12 were closed, because #33 (already closed) was moved into it on Nov 1. Only #138 and #141 were open. The update at the top ("15 of 19") counts #33.