# Project Status Update — October 6, 2026

## Overall Status: 🟡 AMBER

Strong velocity this week — six major feature areas closed out (#1 Project Setup, #6
Frontend Scaffold, #7 Backend/DB/Auth, #8 DevOps & AI Config, #9 Market Data Ingestion,
#10 Alpaca Broker Integration), including wiring the broker to the encrypted credential
vault and verifying the local LLM end-to-end against a live model.

Status is Amber rather than Green because: 
(1) two PRs under review today surfaced real
correctness gaps — a hardcoded risk limit that ignores existing per-agent configuration
(#87), and undocumented behavior changes in market-data fetching that needed direct
clarification before they could be trusted (#86)
(2) the sprint's primary deliverable —
core risk policies and agentic reasoning — is only partially started. Neither issue is
blocking today, but both carry schedule risk against the Oct 13 Sprint 1 deadline if not
tracked to closure.

## Feature Status

| Feature | Started | Design | Dev Complete | Tested | Integrated |
|---|---|---|---|---|---|
| Frontend Setup & UI Scaffold | ✅ | ✅ | ✅ | ✅ | ✅ |
| Backend, DB & Authentication | ✅ | ✅ | ✅ | ✅ | ✅ |
| DevOps & CI/CD Configuration | ✅ | ✅ | ✅ | ✅ | ✅ |
| Market Data Ingestion (OHLCV + Indicators) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Alpaca Broker Integration | ✅ | ✅ | ✅ | ✅ | ✅ |
| Encrypted Alpaca Credential Vault | ✅ | ✅ | ✅ | ✅ | ✅ |
| Local LLM Install & Verification | ✅ | ✅ | ✅ | ✅ | ✅ |
| Structured LLM Output / Tool Schema | ✅ | ✅ | 🟡 partial | 🟡 partial | 🟡 partial |
| Market Data Quality Validation | ✅ | ✅ | ✅ | ✅ | 🟡 pending merge (PR #86) |
| Core Risk Policies (max allocation, etc.) | ✅ | ✅ | 🟡 partial | 🟡 partial | ⬜ |
| Agentic Reasoning & Tool Orchestration | 🟡 in progress | 🟡 in progress | ⬜ | ⬜ | ⬜ |
| Paper Order Execution | 🟡 in progress | 🟡 in progress | ⬜ | ⬜ | ⬜ |
| Human Approval Workflow | 🟡 in progress | ⬜ | ⬜ | ⬜ | ⬜ |
| Dashboard & Observability | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| Samruddhi | Merged #52 (Tool Schema Definition & Validation) and #57 (Encrypted Alpaca Credential Vault); resolved merge conflicts against `main`; reviewed PRs #59, #65, #86, #87 | #27 Validate/repair malformed LLM output; fix hardcoded limit on #29; #33 Agent Reasoning & Audit Trail UI |
| Dhruv | Merged #51 (configuration); opened PR #86 (market data validation) and addressed review feedback on free-tier API constraints | Close out PR #86; #28 Execute scheduled decision cycles; #32 Real-Time Portfolio UI |
| Sandhya | Opened PR #87 (enforce maximum allocation) | Fix #29 to read per-agent config instead of a hardcoded limit; #30 Enforce sufficient cash/reserve; #31 Market-hours validation |
| Jared | Merged #59 (install & verify local LLM) and #65 (wire broker to credential vault, closing #7) | #67 Versioned system prompt architecture; #69 Persist agent-cycle state |


## Resource Utilization

| Team Member | Last Week | This Week |
|---|---|---|
| **Samruddhi** | Merged #37 (FastAPI + Async PostgreSQL setup, closing #17), #40 (JWT auth, closing #18), #41 (Login/Register UI, closing #39), #49 (Abstracted LLM Client Factory, closing #21), #50 (Fetch Candlestick OHLCV Data, closing #22), #52 (Tool Schema Definition & Validation, closing #26), and #57 (Encrypted Alpaca Credential Vault, closing #19) — on #57, fixed all 5 of Jared's review findings (invalid Fernet key placeholder, missing fail-fast on a bad encryption key, missing DB-level uniqueness constraint, docstring overclaiming key-rotation support, missing tests) and resolved a merge conflict against `main`. Reviewed and approved #59 and #65; reviewed #86 and #87, raising concrete issues in both. | Assigned: #27 (validate/repair malformed LLM output), #29 (fix hardcoded allocation limit), #30, #31, #33, #60, #62, #63, #66, #67, #68, #69, #70, #72, #73, #76, #78, #79, #82, plus shared #84/#85 (end-to-end workflow, final testing). Immediate focus: #27, #29 fix, #33. |
| **Dhruv** | Merged #47 (DB schemas/enums/models) and #48 (configuration). Merged #51 (configuration) — bundled several fixes: a 72-byte password-length validation bug, a Docker Compose update, a merge-conflict resolution, Alpaca order-placement integration, Swagger UI endpoint wiring, and CI/CD fixes. Opened PR #86 (market data quality validation) and, in review, clarified that the free-tier Alpaca API forces per-symbol requests, the IEX feed, and a relaxed bar-count check. | Assigned: #28, #32, #60, #62, #67, #69, #74 (shared w/ Sandhya), #77 (shared w/ Sandhya), #78, #80 (shared w/ Sandhya), plus shared #84/#85. Immediate focus: close out PR #86, then #28, #32. |
| **Sandhya** | Merged #46 (Technical Indicator Math, closing #23). Opened PR #87 (enforce maximum allocation, closing #29) — currently under review. | Assigned: #29 (fix to read per-agent config instead of hardcoded limit), #30, #31, #34, #38, #63, #66, #68, #70, #72, #73, #74 (shared), #76, #77 (shared), #79, #80 (shared), #82, plus shared #84/#85. Immediate focus: #29 fix, #30, #31. |
| **Jared** | Merged #36 (Frontend Setup & UI Scaffold), #44 (fixed a password-crash bug #42, isolated the test DB from the app DB #43), #45 (CI pipeline, closing #20), #59 (install & verify local LLM, closing #56), and #65 (wired the broker to the credential vault, closing #7). Also did a project-hygiene pass this morning, manually closing 11 stale issues/epics that were already functionally done but not yet marked closed on GitHub: #1, #6, #8, #9, #10, #24, #25, #35, #38, #53, #54, #55. | Not individually assigned to any open story right now — only on the shared end-of-project issues #84 (end-to-end workflow) and #85 (final testing & documentation) alongside the rest of the team. |


## Team Activities

- **Code review: PR #57 (Encrypted Credential Vault)** — Purpose: pre-merge review.
  Participants: Jared (reviewer), Samruddhi (author). Outcome: 5 findings raised (invalid
  Fernet key placeholder, missing fail-fast on a bad encryption key, missing DB-level
  uniqueness constraint, docstring overclaiming key-rotation support, missing tests) — all
  fixed and verified before merge.
- **Code review: PR #65 (Broker ↔ Credential Vault wiring)** — Purpose: pre-merge review
  closing issue #7. Participants: Dhruv (reviewer/approver), Jared (author). Outcome:
  approved; vault-primary / dev-only-fallback credential resolution design confirmed
  during review.
- **Code review: PR #86 (Market Data Quality Validation)** — Purpose: pre-merge review.
  Participants: Samruddhi (reviewer), Dhruv (author). Outcome: three concerns raised
  (sequential per-symbol requests, a disabled bar-count check, an undocumented feed/lookback
  change); Dhruv clarified all three are required workarounds for free-tier Alpaca API
  limits. Concerns withdrawn, approved pending a documentation follow-up.
- **Code review: PR #87 (Enforce Maximum Allocation)** — Purpose: pre-merge review.
  Participants: Samruddhi (reviewer), Sandhya (author). Outcome: tests confirmed correct,
  but the 10% cap was found to be hardcoded instead of reading the existing per-agent
  `max_symbol_allocation` config field — fix requested before merge, currently open.

## Changes and Major Decisions

- **Design decision — credential resolution order (PR #65):** The broker now resolves
  Alpaca credentials vault-first, with a `.env`/header fallback only when
  `APP_ENV=development`; a connected-but-undecryptable account fails loudly (500) instead
  of silently falling back. Reason: enforce encryption on the live trading path without
  breaking the shared local dev/demo flow. Impact: production/staging can no longer trade
  using plaintext fallback credentials.
- **Technical/approach change — market data fetch strategy (PR #86):** Switched from one
  batched multi-symbol Alpaca request to one request per symbol, pinned to
  `feed=DataFeed.IEX`, with a relaxed minimum-bar-count check. Reason: the team's free-tier
  Alpaca keys return 0 bars for every symbol under the previous batched/strict-tier
  assumptions. Impact: more outbound requests per call to `/market-data/bars` (higher
  latency, more rate-limit exposure) — accepted as necessary given the account tier.
- **Process note — risk policy (#29 / PR #87):** The maximum-allocation policy was found
  during review to enforce a flat 10% ceiling rather than the existing per-agent
  `max_symbol_allocation` config field. Being corrected before merge so per-agent limits
  configured below 10% are actually honored.
