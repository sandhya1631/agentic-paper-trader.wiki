# Solution Overview

## What we're building

Agentic Paper Trader is a full-stack, autonomous trading system that connects a Large
Language Model (LLM) to a simulated brokerage account (Alpaca Paper Trading) through a
strict, deterministic safety layer. It is not a trading-signal app for humans to read —
the agent itself decides and acts, within hardcoded limits that no LLM output can override.

**Type of application:** A containerized, multi-service web application consisting of:
- A background **agent service** (Python) that polls market data on a fixed schedule,
  asks an LLM to reason over it, and validates/executes any resulting trade decision
- A **web dashboard** (Next.js + Tailwind) that lets a human operator observe the agent's
  activity and exercise control — trigger a cycle on demand, approve or reject a proposed
  trade, and (for an admin) activate an emergency kill switch
- A **PostgreSQL database** that stores a full audit trail of every decision, whether
  it was approved or rejected, and the market context behind it

**Hosting:** All services are defined in one Docker Compose file (the Ollama model runs on the
host), keeping the agent loop, the API/backend, the dashboard, and the database reproducible
across every team member's machine. The project is also deployed to the cloud: **Render**
builds and runs the backend from `main`, **Vercel** builds the frontend, each on every merge,
and **Supabase** hosts the database. A separate CD workflow publishes backend and frontend
images to GHCR; no deployment uses them. A full distributed/multi-region deployment is out of
scope for this semester.

**Types of users:**
- **The Aspiring Retail Investor** — wants systematic, emotion-free trading without
  writing code
- **The Student/Academic Researcher** — wants a sandbox to experiment with agent
  tool-calling and prompt strategies without building broker plumbing from scratch
- **The Risk-Conscious Trader** — needs hardcoded guardrails that a human (or an LLM)
  cannot override in the moment

All three interact with the system the same way: they set up and schedule the agent and observe
its behavior through the dashboard, where an operator can also edit the agent's watchlist and
approval mode (#141/#138). Depending on the agent's approval mode, an operator
may also approve or reject each proposed trade before it executes (or let it run fully
autonomously), and can trigger a cycle; an admin can also hit the kill switch. Every trade the agent proposes
flows through the deterministic safety layer. The one exception to that layer is a clearly
labeled manual order ticket for operators (used for demos): it is a human override that the kill
switch still blocks, but it does not run the risk policies.

## Why this architecture

The central risk in this project isn't market risk — it's that LLMs are probabilistic and
can hallucinate numbers, miscalculate position sizing, or emit malformed instructions. We
chose a **three-layer separation of concerns** specifically to contain that risk:

1. **Context Layer** — deterministic, code-only. Computes exact indicators (RSI, SMA, MACD, ATR, relative volume and the trend regime) from
   real price data using Python math libraries, and reads the real paper account (cash,
   positions, open orders, market status). The LLM never does this math itself, and if the
   account can't be read the context says so and the agent holds instead of guessing.
2. **Reasoning Layer** — the LLM only reasons over already-computed, trusted context and
   emits one structured JSON decision (BUY, SELL or HOLD, with a quantity and its reasoning).
   It cannot execute anything directly.

   ![Audit trail for BUY 10 GOOGL: the prompt revision and the raw JSON decision](https://github.com/user-attachments/assets/2a7f834b-d210-42b9-877b-11d04460e23f)
   *The exact prompt and the bare JSON decision the model returned for BUY 10 GOOGL (Dec 1, 2026). It is checked before anything else happens.*

3. **Execution & Safety Layer** — deterministic code re-validates every LLM-proposed action
   against hardcoded rules (a configurable max per-symbol allocation, cash-reserve and
   trading-hours checks, daily loss/order limits, duplicate-order and kill-switch checks)
   before it ever reaches the Alpaca API. A structurally valid order is still rejected if it
   violates a safety rule. The broker gateway itself recomputes the HMAC-signed policy token
   from that evaluation and refuses the order if the token is forged, doesn't match the order
   or is more than 60 seconds old (#123), so an agent order can't reach Alpaca without passing
   these rules.

![Policy table for BUY 3 NVDA: every policy passes except P-012, the daily order cap](https://github.com/user-attachments/assets/cb19480a-8abb-4713-b0b8-a854eba9362f)
*Dec 1, 2026, 3:38 PM: BUY 3 NVDA passes every policy except P-012 (60 orders today, the daily cap). It is denied and no order is sent.*

https://github.com/user-attachments/assets/10ebf701-2a8a-4b46-8a6e-f526516865ce

*The same denial on screen, from the failed check to the rejected decision.*

**Alternatives we considered and rejected:**
- *Let the LLM call the broker API directly* — rejected, because a single hallucinated
  parameter (e.g. wrong share count) could execute a real, unintended trade with no
  checkpoint in between.
- *A fully rules-based system with no LLM at all* — rejected, because it removes the
  natural-language reasoning and multi-factor synthesis (news, indicators, context) that
  is the actual subject of this project; it would just be a traditional trading bot.
- *Human-in-the-loop approval* — **adopted as a configurable mode, not rejected.** Each
  agent has an approval mode (OBSERVE_ONLY / REQUIRED / AUTO); the default is REQUIRED, so every
  BUY/SELL proposal parks in a Pending Approval state, shown with a non-binding preview of the
  policy results, for an operator to approve or reject. On approval the policies are evaluated
  again against fresh account state, and only an allowed order is sent. Fully
  autonomous (AUTO) operation is also supported. Every order the agent sends passes the
  deterministic, code-level review in every mode, and that review cannot be overridden
  (OBSERVE_ONLY sends no orders at all); human approval is layered on top of it, not instead of it.

![Approvals: a SELL of 5 META shares with the model's rationale and Approve and Reject buttons](https://github.com/user-attachments/assets/3ee086c9-44ee-4085-a4c5-d6b703eefc1d)
*REQUIRED mode on Dec 1, 2026: a scheduled SELL 5 META waits for a person, with a non-binding policy preview.*

https://github.com/user-attachments/assets/bb314569-ebd5-48c8-a6d0-6a3812676990

*A person approves at 12:28 PM; the policies run again on fresh data before the paper order is sent.*

https://github.com/user-attachments/assets/65f27fab-45f2-4d6a-bba3-98c864f6024e

*Switching to AUTO shows a warning and asks for confirmation; the change is recorded in the audit log.*

This separation means the system's safety properties don't depend on the LLM behaving
well — they hold even if the LLM is wrong, inconsistent, or adversarially prompted.