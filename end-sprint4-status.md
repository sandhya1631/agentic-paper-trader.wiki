# Project Status Update — December 1, 2026

*End of Sprint 4 · Reporting period: Nov 24 – Dec 1*

## Overall Status: 🟢 GREEN

The application is complete and has been proven on a full live market day. All planned Sprint 4 features and fixes are merged: nine changes this week, each reviewed and tested first. 28 of the 33 cards in the Sprint 4 milestone are closed, 12 of them this week. The 5 still open are the multi-day trading run on the deployed website, final documentation, custom strategies (in review), small follow-ups to the database work, and the parent acceptance card.

## High Level Overview

This week the team finished the last features and fixes. Orders now show as filled on their own once the broker completes them, the dashboard looks like a real brokerage account, and every approved order is checked for tampering before it is sent. Restarts are safer, several smaller problems found in testing are fixed, and database changes are now applied in a safer, versioned way. Every change was reviewed and tested before it was merged, and the live website was checked after each update.

On December 1 we recorded a full trading day. The agent ran on its own every 15 minutes from the open to the close (one run, at 10:06, was lost to a laptop memory problem), and placed 60 paper trades (53 buys and 7 sells). Every trade passed the safety checks and was completed. A person approved one trade on camera. After the daily trade limit was reached, the agent's remaining 11 trades were blocked, as designed.

![Trade history after the 2:38 PM sweep: three SELLs and a BUY filled](https://github.com/user-attachments/assets/e21b7f04-8e53-4d6c-b9cd-3d611cb905cd)
*The trade history after the 2:38 PM sweep on Dec 1, 2026: three SELLs and a BUY, all filled.*

## Feature Status

| Feature | Started | Design | Dev Complete | Tested | Integrated |
|---|:-:|:-:|:-:|:-:|:-:|
| Strategy Choice, Strategy Comparison & Usage in the Timeline | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cancel a Manual Run | ✅ | ✅ | ✅ | ✅ | ✅ |
| Scheduled Runs on the Website (no paid worker) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Safe Recovery After a Restart | ✅ | ✅ | ✅ | ✅ | ✅ |
| Clear Error When the AI Model Is Down | ✅ | ✅ | ✅ | ✅ | ✅ |
| Local AI Model Timeout Settings | ✅ | ✅ | ✅ | ✅ | ✅ |
| Users' Own AI Keys | ✅ | ✅ | ✅ | ✅ | ✅ |
| Tamper Check on Approved Orders | ✅ | ✅ | ✅ | ✅ | ✅ |
| Automatic Order-Fill Updates | ✅ | ✅ | ✅ | ✅ | ✅ |
| Brokerage-Style Dashboard (performance, holdings, trade history) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Fixes from Testing (strategy saving, approvals, scheduling) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Deployment Guide & Production Check | ✅ | ✅ | ✅ | ✅ | ✅ |
| Database Migrations | ✅ | ✅ | ✅ | ✅ | ✅ |
| Live Tests Against the Real Broker and Claude | ✅ | ✅ | ✅ | ✅ | ✅ |
| Recorded Full Trading Day | ✅ | ✅ | ✅ | ✅ | ✅ |
| Custom Strategies (in review) | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| Multi-Day Trading Run on the Website | ⬜ | ✅ | ⬜ | ⬜ | ⬜ |
| Final Documentation | ✅ | ✅ | ⬜ | ⬜ | ⬜ |

## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| **Samruddhi** | Tested the application and reviewed the team's changes. Fixed order tracking and two approval and scheduling bugs, and added database migrations. | Finish the database follow-ups. |
| **Dhruv** | Built custom strategies (in review) and reviewed the team's changes. | Finish custom strategies after review. |
| **Sandhya** | Created the presentation for the final group project. Checked the live website. | Finalize the presentation. |
| **Jared** | Built the new dashboard, the tamper check and safer restart recovery. Reviewed and tested the open changes, and planned and recorded the full trading day. | Publish the trading-day results to the wiki; final documentation. |

## Team Activities

- **Full-day trading test (Nov 24)**: Purpose: see how the agent behaves over a whole market day. Participants: Jared. Outcome: 30 trades; the settings for the recorded day were chosen from it.
- **Review and testing of all open changes (Nov 29–30)**: Purpose: check every change against its card before the recorded day. Participants: Jared, Samruddhi, Dhruv. Outcome: eight changes merged outside market hours, with the live website checked after each; the database migrations followed on Dec 1, after the close.
- **Live test against the real broker and Claude (Nov 30)**: Purpose: confirm the app works with real services, not test doubles. Participants: Jared. Outcome: passed.
- **Production check (Dec 1)**: Purpose: confirm the deployed website and its settings. Participants: Sandhya. Outcome: all checks passed.
- **Recorded full trading day (Dec 1)**: Purpose: show the complete system trading a live market day on video. Participants: Jared, with the team. Outcome: 25 runs filmed, 60 paper trades completed, and one trade approved by a person on camera. Results: [Business-Day Run Results](../wiki/Business-Day-Run-Results).
- **Final presentation**: Purpose: prepare the final group project presentation. Participants: Sandhya. Outcome: presentation created.

## Changes and Major Decisions

- **OpenAI is out of scope.** Reason: the team uses and tests only the local model and Claude; the code still supports OpenAI. Impact: only those two are tested; the live website still uses OpenAI, which is a settings change away from Claude.
- **The full trading day was recorded on a local copy of the app.** Reason: the free hosting goes to sleep and wasn't ready in time for a day of unattended trading. Impact: the complete system was shown with real paper trades; the multi-day run on the website stays open.
- **Approved orders are checked for tampering.** Reason: a forged or altered approval could otherwise reach the broker. Impact: such an order is refused before anything is sent.
- **Filled orders update on their own.** Reason: orders stayed "submitted" after the broker completed them. Impact: the history shows every fill without anyone checking the broker by hand.
- **Database changes use versioned migrations.** Reason: older databases couldn't be updated reliably. Impact: a migration step brings the database up to date before the app starts (automatically in Docker), and custom strategies must include a migration before they merge.
