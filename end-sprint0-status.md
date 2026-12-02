# End Sprint 0 Status

**Date:** Sept 29, 2026

## Completed
| Issue | Story |
|---|---|
| #15 | Client Scaffold & Tailwind Setup |
| #16 | API Client & Auth Interceptors |
| #17 | FastAPI & Async PostgreSQL Setup |
| #18 | User Authentication & JWT Auth |
| #20 | GitHub Actions CI Pipeline |
| #21 | Abstracted LLM Client Factory |
| #23 | Technical Indicator Math |
| #39 | Login & Register Page UI |

## Not completed — carried into Sprint 2
- #19 — Encrypted Alpaca Credential Vault
- #24 — Account & Portfolio Polling
- #25 — Order Placement & Confirmation

## Still open, unscheduled
- #22 — Fetch Candlestick OHLCV Data (built, PR pending merge)
- #35 — Docker Compose Environment (has known issues from review, needs rework)

## Retrospective notes
Core infrastructure (auth, database, CI, frontend scaffold) landed as planned. Broker/credential integration (#19, #24, #25) took longer than estimated due to dependency on a working Alpaca account and encryption design — moved to Sprint 2 rather than rushed.

## Corrections (added December 1, 2026)

- "#21 | Abstracted LLM Client Factory" is listed as completed on Sept 29: its PR #49 was opened that morning and merged on Sept 30 (19:48), which closed #21. On Sept 29 it was still open, in review.
- *Completed* leaves out #42 (over-long or weak passwords crashed `POST /auth/register` with a 500) and #43 (isolate the test suite from the application database). Both were in the Sprint 0 milestone (named "Sprint 1" until Sept 29) and closed on Sept 28, when PR #44 merged.
- "Still open, unscheduled": #22 and #35 had been in the Sprint 0 milestone since Sept 18, and start-sprint0-plan lists #22, so both were open Sprint 0 items, not unscheduled. #22 closed on Oct 3 (PR #50) and #35 on Oct 5.
