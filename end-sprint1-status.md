# Project Status Update — October 13, 2026

*End of Sprint 1 · Reporting period: Oct 6 – Oct 12*

## Overall Status: 🟢 GREEN

Good progress this week: data validation, risk policies, and the first agent cycle are done, and the backend is deployed. The project is on track; remaining items (order execution, approval, dashboard, frontend deploy) are planned for Sprint 2.

## High Level Overview
Over the past two weeks, the team laid down the full foundation of the paper-trading assistant and got all of its major pieces working together for the first time. They set up the shared project environment so the whole system can be started up reliably on any team member's machine, and added automatic checks that test every new change before it's accepted. They built the account side of the app, letting people securely sign up and log in, and made sure the sensitive trading-account keys are stored in a safe, scrambled form. On screen, they created the first version of the website — a clean layout with a top menu and side navigation, login and registration pages, and views that show the portfolio, current holdings, and a running record of the assistant's decisions. Behind the scenes, the system can now pull in real market price history, double-check that the data is clean, and calculate the standard market indicators the assistant relies on. It can also connect to the simulated brokerage to check the account, see current positions, and place practice orders. The assistant itself began reasoning over this information to suggest buy, sell, or hold decisions, which are saved for later review. Most importantly, the team put the core safety rules in place: the assistant can't risk more than a set share of the money at once, can't trade without enough cash held in reserve, can't trade outside market hours, and can't accidentally run two decision cycles on top of each other — with a manual "run it now" button added as well. In short, Sprint 1 turned the idea into a real, end-to-end working system with its most important safety limits already enforced.

## Feature Status

| Feature | Started | Design | Dev Complete | Tested | Integrated |
|---|---|---|---|---|---|
| Project Setup (Frontend/Backend/DevOps) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market Data Ingestion & Indicators | ✅ | ✅ | ✅ | ✅ | ✅ |
| Alpaca Broker Integration (account/positions/orders) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Encrypted Credential Vault | ✅ | ✅ | ✅ | ✅ | ✅ |
| Local LLM (Ollama) Integration | ✅ | ✅ | ✅ | ✅ | ✅ |
| Decision-Proposal Schema & Tool Validation | ✅ | ✅ | ✅ | ✅ | ✅ |
| Agent Context & Orchestration Loop | ✅ | ✅ | ✅ | ✅ | ✅ |
| Manual Cycle Triggering (no-overlap) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Core Risk Policies (P-001–P-012 logic) | ✅ | ✅ | ✅ | ✅ | ⬜ not wired into agent cycle |
| Market-Hours Enforcement | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cash/Reserve Enforcement | ✅ | ✅ | ✅ | ✅ | ✅ |
| Human Approval Workflow | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Dashboard & Observability | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| **Samruddhi** | Added broker tests; tested the agent cycle end to end; started overlap prevention. | Finish overlap prevention. |
| **Dhruv** | Finished data validation and the first agent cycle (LLM proposal saved to database). | Connect risk checks to the agent cycle; start order execution. |
| **Sandhya** | Finished risk policies; deployed backend to Render; started market-hours check. | Finish market-hours check. |
| **Jared** | TODO | TODO |

## Team Activities

- **Review and end-to-end test of the agent cycle**: Purpose: verify before merge. Participants: Samruddhi, Dhruv. Outcome: test passed; lint and validation fixes added; merged.
- **Backend deployment**: Purpose: put the backend online. Participants: Sandhya, Dhruv. Outcome: live on Render, connected to the database.

## Changes and Major Decisions

- **Risk policies are simple, deterministic checks.** Any failure blocks the trade. Reason: safety. Impact: the broker is only called after all checks pass.
- **BUY/SELL proposals must have a positive quantity.** Reason: a missing quantity silently became zero. Impact: safer decisions.
- **Data errors now fail the cycle.** Reason: missing data should not look like "no data". Impact: more reliable cycles.
- **Hosting: Render (backend), Vercel (frontend), Supabase (database).** Deployed backend uses OpenAI since the local model cannot run on Render's free tier.