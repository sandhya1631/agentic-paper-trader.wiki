# Product Backlog - LLM Trading Agent

> Each epic, feature, and story links to its tracking issue on GitHub.
> Board: https://github.com/users/sandhya1631/projects/2
> **Last reconciled: 2026-11-18** against origin/main @ `cd738df` and the live issue tree
> (open + closed). This replaces the earlier wiki version, whose issue numbering had drifted.

**Status legend:** [Done] = closed / merged · [Sprint 4] = open in the current (final) sprint.
An epic or feature marked Done has its GitHub issue closed. Stories filed after it closed are not
its sub-issues on GitHub, so some of them are still open and listed beneath it.

**Delivery snapshot (stories + chores + bugs):** 90 done · 15 open, all in Sprint 4 (10 of Sprint 4's 25 are done) · Sprints 0-3 complete.
Epics #1-#4 and every feature except #83 are closed; Epic #5 and Feature #83 stay open until #85 and #190 close.

---

## Target Users

### The Aspiring Retail Investor
**Pain Point** - Wants to trade systematically but lacks coding knowledge or time to watch charts all day.
**Impact** - Can deploy a personalized, autonomous trading agent in a risk-free paper environment to test strategies without losing real savings.

### The Student & Academic Researcher
**Pain Point** - Studying algorithmic trading and LLM capabilities but hindered by complex broker infrastructure.
**Impact** - A plug-and-play platform to experiment with prompt strategies, agent tool calling, and deterministic guardrails.

### The Risk-Conscious Trader
**Pain Point** - Suffers from revenge trading and over-leveraging.
**Impact** - Hardcoded safety barriers that physically prevent impulsive, destructive orders from reaching the exchange.

---

## [Epic 0: Project Setup](https://github.com/sandhya1631/agentic-paper-trader/issues/1) - Done (Sprint 0)

### [Feature 0.1: Frontend Setup & UI Scaffold](https://github.com/sandhya1631/agentic-paper-trader/issues/6) - [Done]
- [Done] **US-0.1.1 - Client Scaffold & Tailwind Setup** ([#15](https://github.com/sandhya1631/agentic-paper-trader/issues/15)) - Next.js 15 + Tailwind v4 app with navigation header, persistent sidebar, base theme.
- [Done] **US-0.1.2 - API Client & Auth Interceptors** ([#16](https://github.com/sandhya1631/agentic-paper-trader/issues/16)) - Centralized fetch client; injects `Bearer <token>`; handles 401 globally.
- [Done] **Login & Register Page UI** ([#38](https://github.com/sandhya1631/agentic-paper-trader/issues/38)) - Functional auth forms wired to the auth API. *(Duplicate [#39](https://github.com/sandhya1631/agentic-paper-trader/issues/39) consolidated here.)*

### [Feature 0.2: Backend, DB & Authentication](https://github.com/sandhya1631/agentic-paper-trader/issues/7) - [Done]
- [Done] **US-0.2.1 - FastAPI endpoint setup + Swagger** ([#17](https://github.com/sandhya1631/agentic-paper-trader/issues/17)) - FastAPI skeleton + auto-docs at `/docs`.
- [Done] **US-0.2.2 - Connect FastAPI to PostgreSQL** ([#53](https://github.com/sandhya1631/agentic-paper-trader/issues/53)) - Async SQLAlchemy to Postgres.
- [Done] **US-0.2.3 - Initial DB Schema & Pydantic Models** ([#54](https://github.com/sandhya1631/agentic-paper-trader/issues/54)) - Core ORM models + schemas.
- [Done] **US-0.2.5 - User Authentication & Authorization** ([#18](https://github.com/sandhya1631/agentic-paper-trader/issues/18)) - bcrypt hashing; `POST /auth/login` → signed JWT; protected routes blocked.
- [Done] **US-0.2.6 - Encrypted Alpaca Credential Vault** ([#19](https://github.com/sandhya1631/agentic-paper-trader/issues/19)) - Fernet-encrypted credentials; runtime decryption for broker calls.
- [Done] **Forgot / reset password flow** ([#166](https://github.com/sandhya1631/agentic-paper-trader/issues/166)) - Single-use reset tokens that expire after 30 minutes, stored only as SHA-256 hashes; the reset link is logged in place of an email. *(Sprint 3; PR #168)*
- [Sprint 4] **US-0.2.7 - Connect Your Own OpenAI or Claude Key** ([#191](https://github.com/sandhya1631/agentic-paper-trader/issues/191)) - *New.* Encrypted and stored like the Alpaca keys, and used only for that user's cycles and replays. A user without one keeps using the server's key (`LLM_SERVER_KEY_FALLBACK`, on by default). *(Sprint 4; PR #213 in review)*

### [Feature 0.3: DevOps, CI/CD & AI Config](https://github.com/sandhya1631/agentic-paper-trader/issues/8) - [Done]
- [Done] **US-0.3.1 - Docker Compose Environment** ([#35](https://github.com/sandhya1631/agentic-paper-trader/issues/35)) - Multi-service stack (now 5 services: postgres, redis, backend, celery-worker, frontend; Ollama runs on the host).
- [Done] **US-0.3.2 - Local Environment Variables** ([#55](https://github.com/sandhya1631/agentic-paper-trader/issues/55)) - `.env` configuration.
- [Done] **US-0.3.3 - Install & Verify Local LLM** ([#56](https://github.com/sandhya1631/agentic-paper-trader/issues/56)) - Ollama local provider verified.
- [Done] **US-0.3.4 - Basic LLM Functionalities** ([#21](https://github.com/sandhya1631/agentic-paper-trader/issues/21)) - Abstracted LLM client factory (OpenAI ↔ Ollama via `LLM_PROVIDER`).
- [Done] **Add a Claude LLM provider and bring the OpenAI client to parity** ([#154](https://github.com/sandhya1631/agentic-paper-trader/issues/154)) - Claude as a third `LLM_PROVIDER` option; OpenAI and Claude use structured output and sanitized errors. *(Sprint 3)*
- [Done] **US-0.3.5 - GitHub Actions CI/CD** ([#20](https://github.com/sandhya1631/agentic-paper-trader/issues/20)) - Ruff + PyTest on PRs. *(Later hardened - see Engineering Housekeeping.)*

---

## [Epic 1: Deterministic Market & Broker Engine](https://github.com/sandhya1631/agentic-paper-trader/issues/2) - Done

### [Feature 1.1: Market Data Ingestion](https://github.com/sandhya1631/agentic-paper-trader/issues/9) - [Done]
- [Done] **US-1.1.1 - Fetch Candlestick OHLCV Data** ([#22](https://github.com/sandhya1631/agentic-paper-trader/issues/22)) - Latest 50 5-min bars for each watchlist symbol (default AAPL, NVDA, SPY); rate-limit retries.
- [Done] **US-1.1.2 - Validate Market Data Quality** ([#58](https://github.com/sandhya1631/agentic-paper-trader/issues/58)) - Rejects stale / duplicate / negative bars.
- [Done] **US-1.1.3 - Technical Indicators (RSI-14, SMA-20, SMA-50)** ([#23](https://github.com/sandhya1631/agentic-paper-trader/issues/23)) - Deterministic, code-computed indicators. PR #174 later added MACD, ATR-14, 20-bar relative volume and a trend regime (see Feature 2.1).
- [Done] **Bug: market snapshots failed early in the trading session (no bar lookback window)** ([#124](https://github.com/sandhya1631/agentic-paper-trader/issues/124))
- [Done] **Fix stale market data: fetch the latest bars first** ([#151](https://github.com/sandhya1631/agentic-paper-trader/issues/151)) - Bars were requested oldest-first, so the freshness policy (P-004) denied every trade; they are now requested newest-first. *(Sprint 3)*

### [Feature 1.2: Alpaca Broker Integration](https://github.com/sandhya1631/agentic-paper-trader/issues/10) - [Done]
- [Done] **US-1.2.1 - Account & Portfolio Polling** ([#24](https://github.com/sandhya1631/agentic-paper-trader/issues/24)) - Cash, buying power, positions into typed models.
- [Done] **US-1.2.2 - Order Placement & Confirmation** ([#25](https://github.com/sandhya1631/agentic-paper-trader/issues/25)) - Dispatch market/limit orders; return broker order id + status.
- [Done] **US-1.2.3 - Retrieve Positions & Open Orders** ([#60](https://github.com/sandhya1631/agentic-paper-trader/issues/60)) - Positions/open-orders retrieval + parsing.
- [Done] **Bug: one notional order blocks the agent's account context and policy evaluation** ([#177](https://github.com/sandhya1631/agentic-paper-trader/issues/177)) - Orders with no quantity (notional) no longer break order parsing, P-010 or P-012. *(Sprint 3; PR #181)*

### [Feature 1.3: Paper Order Execution](https://github.com/sandhya1631/agentic-paper-trader/issues/61) - [Done]
- [Done] **US-1.3.1 - Submit an Approved Paper Order** ([#62](https://github.com/sandhya1631/agentic-paper-trader/issues/62)) - Broker gateway accepts only a fully-approved order; stores client + broker order IDs. *(Sprint 2)*
- [Done] **US-1.3.2 - Confirm & Restore Order Status** ([#63](https://github.com/sandhya1631/agentic-paper-trader/issues/63)) - Status retrievable by client order id; reconciliation prevents duplicate submissions. *(Sprint 2)*

---

## [Epic 2: Agentic Reasoning & Tool Orchestration](https://github.com/sandhya1631/agentic-paper-trader/issues/3) - Done

### [Feature 2.1: Agent Context & Prompt Construction](https://github.com/sandhya1631/agentic-paper-trader/issues/64) - [Done]
- [Done] **US-2.1.1 - Build the Structured Agent Context** ([#66](https://github.com/sandhya1631/agentic-paper-trader/issues/66)) - Trusted, code-built context snapshot for the LLM. *(Sprint 1)*
- [Done] **US-2.1.2 - Versioned System Prompt Architecture** ([#67](https://github.com/sandhya1631/agentic-paper-trader/issues/67)) - Versioned prompt; permits only BUY/SELL/HOLD; requires evidence; HOLD on uncertainty. *(Sprint 2)*
- [Done] **Feed the real account, positions, open orders and market status into the agent context** ([#172](https://github.com/sandhya1631/agentic-paper-trader/issues/172)) - The LLM sees the live paper account instead of placeholder numbers, and must HOLD when it can't be read (prompt revision 1.2.0). *(Sprint 3)*
- [Done] **Richer indicators, strategy prompts and replay (PR #174, no issue)** - MACD, ATR-14, relative volume and a trend regime in the context; seven strategy prompts (S-001 to S-007) plus DYNAMIC, which picks one per cycle and records why; and an offline replay endpoint (`POST /agent/replay`). *(Sprint 3)*
- [Sprint 4] **US-2.1.3 - Choose the Production Strategy with a Historical Replay** ([#188](https://github.com/sandhya1631/agentic-paper-trader/issues/188)) - *New.* Compare strategies S-001 to S-007 and DYNAMIC on recent bars, record the choice on the wiki, and restrict `/agent/replay` to operators. Partly done: the replay screen shipped in #194; the comparison, the decision and the operator-only route are still open. *(Sprint 4)*
- [Done] **Compare Strategies Against Historical Data (Replay) from the UI** ([#194](https://github.com/sandhya1631/agentic-paper-trader/issues/194)) - A Settings card replays a strategy on one symbol's latest bars. *(Sprint 4; PR #196)*

### [Feature 2.2: Structured LLM Output](https://github.com/sandhya1631/agentic-paper-trader/issues/11) - [Done]
- [Done] **US-2.2.1 - Define the Decision-Proposal Schema** ([#26](https://github.com/sandhya1631/agentic-paper-trader/issues/26)) - Strict schema; malformed JSON fails validation, never reaches the broker. *(Sprint 1)*
- [Done] **US-2.2.2 - Validate & Repair Malformed LLM Output** ([#27](https://github.com/sandhya1631/agentic-paper-trader/issues/27)) - One repair attempt; unresolved output ends the cycle; no guessed values. *(Sprint 2)*
- [Done] **Bug: Ollama decisions missed required fields** ([#202](https://github.com/sandhya1631/agentic-paper-trader/issues/202)) - Ollama is now given the decision schema as its output format, so its replies carry every field. *(Sprint 4; fixed in PR #192)*
- [Sprint 4] **US-2.2.3 - Configure the Local Model's Request Timeout and Keep-Alive** ([#203](https://github.com/sandhya1631/agentic-paper-trader/issues/203)) - *New.* Server defaults of 180 s and 10 minutes, overridable per agent in Settings, so the first cycle of a sweep no longer times out on a CPU-only machine. *(Sprint 4; PR #207 in review)*

### [Feature 2.3: Agent Execution Loop](https://github.com/sandhya1631/agentic-paper-trader/issues/12) - [Done]
- [Done] **US-2.3.1 - Execute Scheduled Decision Cycles** ([#28](https://github.com/sandhya1631/agentic-paper-trader/issues/28)) - Scheduled cycles (default every 15 min) gated by market clock, agent state, kill switch. *(Sprint 2)*
- [Done] **US-2.3.1.1 - Convert Scheduler to Celery + Redis** ([#112](https://github.com/sandhya1631/agentic-paper-trader/issues/112)) - Scheduled cycles run on a Celery worker via Redis (APScheduler in the API dispatches them). *(Sprint 2)*
- [Done] **US-2.3.2 - Support Manual Cycle Triggering** ([#68](https://github.com/sandhya1631/agentic-paper-trader/issues/68)) - On-demand cycle run + overlap guard. *(Sprint 1)*
- [Done] **US-2.3.3 - Persist Complete Agent-Cycle State** ([#69](https://github.com/sandhya1631/agentic-paper-trader/issues/69)) - Store trigger, snapshot, prompt, proposal, policies, approval, broker result, failure reason. *(Sprint 3)*
- [Done] **Backend: `GET /agent/cycles` list endpoint** ([#119](https://github.com/sandhya1631/agentic-paper-trader/issues/119)) - *New.* Paginated, user-scoped cycle list feeding the dashboard, timeline, and audit views. *(Sprint 3; completes #69.)*
- [Done] **Backend: Evaluate & persist a policy decision per cycle** ([#121](https://github.com/sandhya1631/agentic-paper-trader/issues/121)) - *New.* Every cycle records a queryable policy result (or `NOT_EVALUATED`), not just AUTO/approved ones. *(Sprint 3; unblocks #81/#82.)*
- [Done] **Evaluate the full watchlist each cycle (multi-symbol decisions)** ([#153](https://github.com/sandhya1631/agentic-paper-trader/issues/153)) - Each scheduled tick runs one cycle per watchlist symbol, and proposals may name any watchlist ticker (previously AAPL-anchored). *(Sprint 3)*
- [Done] **Harden the watchlist sweep** ([#156](https://github.com/sandhya1631/agentic-paper-trader/issues/156)) - A per-agent Postgres advisory lock serializes manual and scheduled cycles; the exposure cap stays per symbol (P-007), now documented. *(Sprint 3)*
- [Done] **Run the watchlist sweep's overlap check before its broker reads** ([#178](https://github.com/sandhya1631/agentic-paper-trader/issues/178)) - A busy agent's tick makes no market-data or account calls. *(Sprint 3; PR #182)*
- [Sprint 4] **Confirm the cycle lock survives long sweeps on the deployed database** ([#180](https://github.com/sandhya1631/agentic-paper-trader/issues/180)) - Needs the deployed Supabase timeout and pooler settings. *(Sprint 4; carried over from Sprint 3)*
- [Done] **Bug: report LLM unavailability as 503 instead of 404/500 on manual cycles** ([#160](https://github.com/sandhya1631/agentic-paper-trader/issues/160)) - An unreachable or misconfigured model now answers 503, and the cycle records `LLM_UNAVAILABLE`. *(Sprint 4; PR #205)*
- [Done] **US-2.3.4 - Run Scheduled Cycles Unattended in Production** ([#184](https://github.com/sandhya1631/agentic-paper-trader/issues/184)) - Ticks can run inside the API process (`SCHEDULER_EXECUTOR=inline`), and a GitHub Actions keep-alive pings the free Render instance during market hours so it doesn't sleep. *(Sprint 4; PR #200)*
- [Done] **Bug: cycles orphaned by an API restart block their agent forever** ([#185](https://github.com/sandhya1631/agentic-paper-trader/issues/185)) - Interrupted cycles are closed out at startup and in the overlap check: `FAILED` (`INTERRUPTED`), or `RECONCILING` for one that was placing an order. *(Sprint 4; PR #204)*
- [Done] **Bug: AUTO cycles never save their final snapshot** ([#186](https://github.com/sandhya1631/agentic-paper-trader/issues/186)) - The execution status and policy evaluation are now saved. *(Sprint 4; PR #204)*
- [Done] **Cancel an In-Progress Manual Cycle from the UI** ([#199](https://github.com/sandhya1631/agentic-paper-trader/issues/199)) - The owner can cancel a manual cycle until it validates; it ends `CANCELLED` and nothing is submitted. *(Sprint 4; backend PR #192, screen PR #201)*
- [Sprint 4] **Bug: orphan recovery can take over an EXECUTING cycle that is still submitting** ([#211](https://github.com/sandhya1631/agentic-paper-trader/issues/211)) - *New.* Follow-up from #204. *(Sprint 4)*

---

## [Epic 3: Deterministic Safety Guardrails & Risk Management](https://github.com/sandhya1631/agentic-paper-trader/issues/4) - Done

### [Feature 3.1: Core Risk Policies](https://github.com/sandhya1631/agentic-paper-trader/issues/13) - [Done]
- [Done] **US-3.1.1 - Enforce the Paper-Trading Endpoint** ([#70](https://github.com/sandhya1631/agentic-paper-trader/issues/70)) - Only the Alpaca paper endpoint is accepted; a live endpoint fails at config/startup. *(Sprint 2)*
- [Done] **US-3.1.2 - Enforce Maximum Allocation** ([#29](https://github.com/sandhya1631/agentic-paper-trader/issues/29)) - Reject buys exceeding the max-allocation cap (P-007). *(Sprint 1)*
- [Done] **US-3.1.3 - Enforce Sufficient Cash & Reserve** ([#30](https://github.com/sandhya1631/agentic-paper-trader/issues/30)) - Block buys when cash/reserve is insufficient (P-008). *(Sprint 1)*
- [Done] **US-3.1.4 - Enforce Market-Hours Validation** ([#31](https://github.com/sandhya1631/agentic-paper-trader/issues/31)) - Block trades when the market is closed (P-003, fail-closed). *(Sprint 1)*

### [Feature 3.2: Operational Safety](https://github.com/sandhya1631/agentic-paper-trader/issues/71) - [Done]
- [Done] **US-3.2.1 - Global Kill Switch** ([#72](https://github.com/sandhya1631/agentic-paper-trader/issues/72)) - Enforcement (final gateway gate + P-002 + scheduler), a required reason to activate it, and an audit log of every toggle. *(Sprint 3)*
- [Done] **US-3.2.2 - Prevent Duplicate & Conflicting Orders** ([#73](https://github.com/sandhya1631/agentic-paper-trader/issues/73)) - Deterministic client_order_id + open-order conflict (P-010). *(Sprint 2)*
- [Done] **US-3.2.3 - Enforce Daily Loss & Order Limits** ([#74](https://github.com/sandhya1631/agentic-paper-trader/issues/74)) - Daily-loss (P-011) + max-orders/day (P-012), wired into the cycle. *(Sprint 2)*
- [Sprint 4] **Security: Cryptographically verify `policy_token` in the gateway** ([#123](https://github.com/sandhya1631/agentic-paper-trader/issues/123)) - *New.* Gateway re-verifies the HMAC token before any POST (hardening deferred from #77). *(Sprint 4)*
- [Done] **Bug: the signed policy_token is stored in snapshots and approvals and returned by the API** ([#175](https://github.com/sandhya1631/agentic-paper-trader/issues/175)) - Policy results are stored without the token, and existing rows are scrubbed at startup. *(Sprint 3; PR #181)*
- [Done] **Bug: cycle triggers and schedule controls don't check the user's role** ([#176](https://github.com/sandhya1631/agentic-paper-trader/issues/176)) - Triggering cycles and starting schedules need OPERATOR or ADMIN, and scheduled ticks skip an owner who was demoted. *(Sprint 3; PR #182)*
- [Done] **Bug: manual override orders bypass the audit trail** ([#162](https://github.com/sandhya1631/agentic-paper-trader/issues/162)) - Every manual order is now recorded in the audit trail. *(Sprint 3; PR #181)*
- [Done] **Bug: the manual order route checks credentials before the kill switch** ([#161](https://github.com/sandhya1631/agentic-paper-trader/issues/161)) - The kill switch is checked first, so a halted manual order is refused with 423 instead of failing with 500. *(Sprint 4; PR #198)*
- [Done] **Kill-switch audit history in Settings (admin)** ([#169](https://github.com/sandhya1631/agentic-paper-trader/issues/169)) - GLOBAL halts and per-user scheduler pauses, newest first. *(Sprint 3; shipped in PR #170)*

### [Feature 3.3: Human Approval](https://github.com/sandhya1631/agentic-paper-trader/issues/75) - [Done]
- [Done] **US-3.3.1 - Request Approval for Safe Proposals** ([#76](https://github.com/sandhya1631/agentic-paper-trader/issues/76)) - Safe proposals enter Pending Approval with details, policies, expiry. *(Sprint 2)*
- [Done] **US-3.3.2 - Approve or Reject a Proposal** ([#77](https://github.com/sandhya1631/agentic-paper-trader/issues/77)) - Actor/time recorded; proposal immutable; expired can't execute; final policy re-check on approve. *(Sprint 2)*
- [Done] **US-3.3.3 - Create the Illegal-Order Test Suite** ([#78](https://github.com/sandhya1631/agentic-paper-trader/issues/78)) - One suite drives allocation/cash/market-hours/stale-data/duplicates/limits/kill-switch through the production path; rejected orders make zero broker calls. *(Sprint 3)*
- [Done] **Frontend: Pending-Approvals Review Screen** ([#120](https://github.com/sandhya1631/agentic-paper-trader/issues/120)) - *New.* Operator UI to review policy evidence + expiry and approve/reject. *(Sprint 3; unblocks #84.)*
- [Sprint 4] **Bug: an approval stays APPROVED when its order was never placed** ([#210](https://github.com/sandhya1631/agentic-paper-trader/issues/210)) - *New.* Follow-up from #204. *(Sprint 4)*

---

## [Epic 4: Operator Dashboard, Observability & Auditing](https://github.com/sandhya1631/agentic-paper-trader/issues/5)

### [Feature 4.1: Live Dashboard & Observability](https://github.com/sandhya1631/agentic-paper-trader/issues/14) - [Done]
- [Done] **US-4.1.1 - Display Account Summary, Positions & Open Orders** ([#79](https://github.com/sandhya1631/agentic-paper-trader/issues/79)) - Equity, buying power, daily P/L, agent state, cycle history. *(Sprint 3; replaces/consolidates the duplicate [#32](https://github.com/sandhya1631/agentic-paper-trader/issues/32) [Done] "Real-Time Portfolio & Positions UI".)*
- [Done] **US-4.1.3 - Manual Trigger & Kill Switch (UI)** ([#34](https://github.com/sandhya1631/agentic-paper-trader/issues/34)) - "Trigger Now" button + emergency "Kill Switch" control (backend already exists). *(Sprint 3)*
- [Done] **Backend: Account-summary snapshot persistence & role-based auth enforcement** ([#150](https://github.com/sandhya1631/agentic-paper-trader/issues/150)) *(Sprint 3)*
- [Done] **US-4.1.4 - Edit Agent Watchlist per User (UI)** ([#138](https://github.com/sandhya1631/agentic-paper-trader/issues/138)) - Add or remove symbols in Settings (up to 20). *(Sprint 3)*
- [Done] **US-4.1.5 - Dynamic Agent Configuration (API + Settings)** ([#141](https://github.com/sandhya1631/agentic-paper-trader/issues/141)) - Watchlist and approval mode via `GET/PATCH /agent/config` (OPERATOR+, logged to `audit_events`); the cadence is still set when the schedule is started. *(Sprint 3)*
- [Done] **Bug: a stopped schedule can't be restarted or re-intervalled from Settings** ([#163](https://github.com/sandhya1631/agentic-paper-trader/issues/163)) - A stopped schedule can be restarted with a new interval. *(Sprint 3; PR #182)*
- [Done] **Refresh Dashboard and Positions data in place instead of blanking the page** ([#164](https://github.com/sandhya1631/agentic-paper-trader/issues/164)) - A refresh stuck past 45 s is replaced instead of blocking later ones. *(Sprint 3; PR #183)*
- [Done] **Bug: the agent-config card loads with unsaved changes for a non-normalized watchlist** ([#179](https://github.com/sandhya1631/agentic-paper-trader/issues/179)) - `/agent/config` returns the normalized watchlist, and P-005 checks it. *(Sprint 3; PR #183)*
- [Done] **US-4.1.6 - Select the Agent's Strategy and Show It in the Timeline** ([#189](https://github.com/sandhya1631/agentic-paper-trader/issues/189)) - A strategy picker in Settings (each change audited as `AGENT_STRATEGY_UPDATED`), plus the strategy used and why on each cycle. *(Sprint 4; PR #193)*
- [Sprint 4] **Bug: changing the strategy with two or more active cycles answers 500 instead of 409** ([#209](https://github.com/sandhya1631/agentic-paper-trader/issues/209)) - *New.* *(Sprint 4)*
- [Sprint 4] **Bug: saving a strategy returns the agent without its watchlist** ([#214](https://github.com/sandhya1631/agentic-paper-trader/issues/214)) - *New.* The Settings card then loses the watchlist and errors; closed PR #206 had a fix. *(Sprint 4)*

### [Feature 4.2: Decision & Audit Views](https://github.com/sandhya1631/agentic-paper-trader/issues/80) - [Done]
- [Done] **US-4.2.1 - Decision Timeline & Policy Evidence** ([#81](https://github.com/sandhya1631/agentic-paper-trader/issues/81)) - Timeline of cycles; each policy shows PASS/FAIL/Not-Applicable with evidence. *(Sprint 3; replaces/consolidates the duplicate [#33](https://github.com/sandhya1631/agentic-paper-trader/issues/33) [Done] "Agent Reasoning & Audit Trail UI".)*
- [Done] **US-4.2.2 - Search & Filter Audit History** ([#82](https://github.com/sandhya1631/agentic-paper-trader/issues/82)) - Filter the timeline by date, action, status and policy decision. *(Sprint 3; PR #171)*
- [Done] **US-4.2.3 - Market page follows the user's watchlist** ([#165](https://github.com/sandhya1631/agentic-paper-trader/issues/165)) - Instead of hard-coded symbols. *(Sprint 3; PR #183)*
- [Done] **Market-Data Visualization** ([#142](https://github.com/sandhya1631/agentic-paper-trader/issues/142)) - Price/indicator charts, symbol detail and a data-freshness indicator. *(Sprint 3; issue title reuses US number 4.2.2.)*
- [Done] **Show Per-Cycle Context/Token Usage in the Audit Timeline** ([#195](https://github.com/sandhya1631/agentic-paper-trader/issues/195)) - Each timeline entry shows the cycle's estimated context size (`GET /agent/cycles/{id}/token-usage`). *(Sprint 4; PR #197)*

### [Feature 4.3: Final Integration & Acceptance](https://github.com/sandhya1631/agentic-paper-trader/issues/83) - [Sprint 4]
- [Done] **US-4.3.1 - Complete the End-to-End Workflow** ([#84](https://github.com/sandhya1631/agentic-paper-trader/issues/84)) - Sign-in → market data → LLM proposal → policies → approval → paper order → audit, through the UI. *(Sprint 3 - the "functions end-to-end" goal.)*
- [Sprint 4] **US-4.3.2 - Final Testing & Documentation** ([#85](https://github.com/sandhya1631/agentic-paper-trader/issues/85)) - Tests, migrations, Docker, CI, architecture/API docs, limitations, demo instructions. *(Sprint 4)*
- [Sprint 4] **US-4.3.3 - Production Trading Run with the Chosen Strategy** ([#190](https://github.com/sandhya1631/agentic-paper-trader/issues/190)) - *New.* At least five trading days in AUTO on the deployed stack, with order reconciliation, a kill-switch drill, one human approval and a results page. *(Sprint 4 - the sprint goal.)*
- [Done] **Agent Observability & Live Operation** ([#143](https://github.com/sandhya1631/agentic-paper-trader/issues/143)) - Scheduler log, LLM health, live refresh, labeled manual override. *(Sprint 3; issue title reuses US number 4.3.2.)*

---

## Cross-cutting: Engineering Housekeeping & Quality

Not part of the epic/feature story tree, but tracked on the board.

- [Done] **Isolate the pytest suite from the app database** ([#43](https://github.com/sandhya1631/agentic-paper-trader/issues/43)) *(Sprint 0)*
- [Done] **Bug: over-long/weak passwords crashed `POST /auth/register` with 500** ([#42](https://github.com/sandhya1631/agentic-paper-trader/issues/42)) *(Sprint 0)*
- [Done] **Centralize scattered module-level constants** ([#94](https://github.com/sandhya1631/agentic-paper-trader/issues/94)) - `app/core/constants.py`. *(Sprint 2)*
- [Done] **Expose backend constants/enums via a single endpoint (no frontend hardcoding)** ([#139](https://github.com/sandhya1631/agentic-paper-trader/issues/139)) *(Sprint 3)*
- [Done] **Test-coverage measurement (backend pytest-cov + frontend Vitest)** ([#96](https://github.com/sandhya1631/agentic-paper-trader/issues/96)) *(Sprint 2)*
- [Done] **Expand Ruff lint scope to all backend packages** ([#97](https://github.com/sandhya1631/agentic-paper-trader/issues/97)) *(Sprint 2)*
- [Done] **Run ESLint in CI (frontend-ci job)** ([#98](https://github.com/sandhya1631/agentic-paper-trader/issues/98)) *(Sprint 2)*
- [Done] **Python type checking (mypy) + pre-commit hooks** ([#99](https://github.com/sandhya1631/agentic-paper-trader/issues/99)) *(Sprint 2)*
- [Sprint 4] **Expand integration-test coverage & CI strategy** ([#100](https://github.com/sandhya1631/agentic-paper-trader/issues/100)) - Broker/LLM/full-cycle integration tests + opt-in CI job. *(Sprint 4; PR #208 in review)*
- [Sprint 4] **Introduce Alembic database migrations** ([#122](https://github.com/sandhya1631/agentic-paper-trader/issues/122)) - *New.* Baseline + wire into Docker & CI; prerequisite for new tables/columns. Time-boxed to week 1 of Sprint 4. *(Sprint 4)*
- [Sprint 4] **Production deployment runbook & post-deploy smoke check** ([#187](https://github.com/sandhya1631/agentic-paper-trader/issues/187)) - *New.* Settings inventory (names only), roles, keys, merge window and rollback, in `docs/` and on the wiki. *(Sprint 4; PR #208 in review; wiki page: [Deployment & Operations](Deployment-&-Operations))*
- [Sprint 4] **Decide the LLM-outage and Ollama follow-ups from #205 and #207** ([#212](https://github.com/sandhya1631/agentic-paper-trader/issues/212)) - *New.* *(Sprint 4)*

---

## Sprint roadmap at a glance

- **Sprint 0** [Done] - Project setup: scaffolds, auth, DB, DevOps, market data, broker basics.
- **Sprint 1** [Done] - Agent reasoning foundations: context, decision schema, manual trigger, core risk policies (allocation/cash/market-hours), data validation, positions/orders.
- **Sprint 2** [Done] - Safe execution: broker gateway, scheduled cycles (Celery/Redis), paper-endpoint enforcement, duplicate/limit guards, versioned prompt, LLM-output repair, approval backend, engineering housekeeping.
- **Sprint 3** [Done] (due 2026-11-10) - *Finish the baseline; the app functions end-to-end:* cycle list/persistence (#69, #119, #121), dashboard (#79) + timeline (#81) + operator controls (#34) + approvals UI (#120), kill-switch completion (#72), illegal-order suite (#78), end-to-end workflow (#84). All of these are done, along with market charts (#142), live-operation views (#143), the constants endpoint (#139), account snapshots (#150), the stale-data fix (#151) and full-watchlist evaluation (#153). Since then agent configuration (#141, #138), the Claude provider (#154), sweep hardening (#156), the live account context (#172), forgot/reset password (#166) and kill-switch history (#169) are done too. The remaining cards (#162-#165 and the 2026-11-09 review follow-ups #175-#179) merged on 2026-11-10 in PRs #181, #182 and #183, along with the strategy registry, DYNAMIC strategy selection and replay endpoint (PR #174, which has no issue). #180 moved to Sprint 4.
- **Sprint 4** [Sprint 4] (due 2026-11-24) - *Run the finished application in production* ([Sprint 4 Objectives](https://github.com/sandhya1631/agentic-paper-trader/wiki/start-sprint4-plan)). **Done:** in-process scheduled cycles (#184), orphaned-cycle recovery and the AUTO snapshot fix (#185, #186), LLM-outage 503s (#160), the kill-switch-first manual order route (#161), strategy selection (#189), the replay screen (#194), per-cycle token usage (#195), manual-cycle cancellation (#199) and the Ollama output-schema fix (#202). **In review:** the runbook and integration tier (#187, #100: PR #208), the local-model timeout and keep-alive (#203: PR #207) and user-owned AI keys (#191: PR #213). **Still open:** the cycle lock on Supabase (#180), the strategy choice (#188), the five-day production trading run (#190), gateway token verification (#123), Alembic migrations (#122, time-boxed to week 1), final testing & documentation (#85), the follow-ups #209-#212 and the strategy-save bug (#214).

> Numbering note: the original wiki page used early planning IDs that have since drifted.
> Notable reconciliations - #32 → #79 and #33 → #81 (duplicates consolidated); the Sprint-3
> net-new items (#119, #120, #121, #122, #123) were added during Sprint 3/4 planning and
> have no legacy US number. Two Sprint-3 stories reuse US numbers that were already taken: #142 is titled
> 4.2.2 (also #82) and #143 is titled 4.3.2 (also #85), so refer to them by issue number.
> Sprint 4's net-new stories use free numbers: 0.2.7 (#191), 2.1.3 (#188), 2.2.3 (#203), 2.3.4 (#184), 4.1.6 (#189) and 4.3.3 (#190).
