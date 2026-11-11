# Sprint 4 Objectives

*Planning doc · Written November 10, 2026 · Milestone "Sprint 4" due November 24, 2026*

**Theme:** Run the finished application in production. The agent trades on its own, with a strategy we chose, on the deployed site.

## Sprint Goal

In Sprint 3 we made the application work end to end through the website: sign-in → market data → LLM proposal → policies → approval → paper order → audit. We proved that journey on our own machines. This sprint we prove it **in production**. By the end of Sprint 4 the agent runs on the deployed stack (frontend on Vercel, backend on Render, database on Supabase). It runs on a schedule, uses a strategy we chose and can justify, and places paper trades during market hours without anyone watching it. Every trade can be traced in the deployed UI from the market snapshot, through the strategy the agent used and why, to the policy checks and the Alpaca order. We also close the safety gaps our own testing found, and we finish the testing and documentation needed for evaluation. The three-layer separation stays intact: the model only proposes, deterministic code decides, and the UI only observes and triggers.

**The calendar constrains us.** The agent can only trade during regular market hours, and there are 10 trading days between November 11 and November 24. So the sprint has two halves. **Week 1** makes production ready and locks the strategy by **Friday, November 13**. **Week 2** is a production trading run of at least five trading days (**November 16–23**), and the final demo is on **November 24**.

## Objectives

We've grouped this sprint's fifteen items into six themes.

### Production Readiness (#184, #185, #186, #180, #187)
**Goal:** Make the deployed system able to trade unattended. Today scheduled cycles need a Celery worker and Redis, and the production backend runs on Render's free tier, which has neither and sleeps after 15 minutes without traffic.
- We will run scheduled cycles inside the API process and keep the service awake during market hours (#184).
- A cycle cut off by a redeploy or restart currently blocks its agent forever, so we will recover those cycles automatically (#185).
- An AUTO cycle's final snapshot is never saved, so we will fix that (#186).
- We will confirm the per-agent cycle lock holds on Supabase (#180).
- We will write the production runbook: settings, roles, keys, smoke check, merge window and rollback (#187).

**Why it matters:** A trading run that silently stops, or leaves holes in the audit trail, proves nothing. These items make the **Execution & Safety layer** and the audit record hold up outside a laptop.

### Trading Strategy (#188, #189)
**Goal:** Choose the strategy the agent trades with, justify it, and make it visible. Sprint 3 added seven strategy prompts (S-001 to S-007), a DYNAMIC mode that picks one based on the market regime, and an offline replay endpoint.
- We will compare the strategies on recent historical data, choose the production strategy and record why (#188).
- We will let an operator select the strategy in Settings, with each change audited, and show in the decision timeline which strategy each cycle used and why (#189).

**Why it matters:** The strategy is the **Reasoning layer**'s main design decision, and we have to be able to defend it. Showing the selected strategy in the timeline keeps our promise of transparency.

### Production Trading Run (#190)
**Goal:** Run the agent in production with the chosen strategy, in AUTO mode, for at least five trading days, and collect the evidence. We will reconcile every order on the Alpaca paper account against our audit trail. We will also run a kill-switch drill and approve or reject one proposal in REQUIRED mode, and we will publish a Production Trading Results page.
**Why it matters:** This objective is the sprint goal made concrete. It is the acceptance test that the whole system, not just the test suite, works end to end in production.

### Safety & Reliability Hardening (#123, #161, #160, #122)
**Goal:** Close the remaining gaps from our own testing.
- The broker gateway will cryptographically verify the policy token (#123).
- The manual-order route will check the kill switch before it reads credentials (#161).
- LLM outages will be reported as 503 / `LLM_UNAVAILABLE` (#160).
- We will introduce database migrations (#122), time-boxed to week 1.

**Why it matters:** #123 closes the last known way around the final execution gate. The others make failures in production clear and recoverable instead of confusing.

### User-Owned AI Keys (#191)
**Goal:** Let each user connect their own OpenAI or Claude key in Settings, the same way they connect their Alpaca paper keys: encrypted when stored, never shown again, and used only for their own agent's cycles. A user who hasn't connected a key keeps using the server's key, so nothing changes for them. Work starts after the readiness gate so it can't delay the trading run.
**Why it matters:** Today one server key pays for every user's cycles, and only whoever administers Render can change it. Per-user keys keep each user's AI usage and cost separate. They also give the AI provider key the same protection our Alpaca credentials already have.

### Final Testing & Documentation (#100, #85)
**Goal:** Leave the project ready for evaluation.
- We will add an opt-in integration-test tier against real services, with a documented way to run it in CI (#100).
- We will finish the documentation (#85):
  - the wiki pages the sidebar links to but that don't exist yet: Sprint 1 Objectives, Data Model, Data Sources, Testing Plans and Testing Results;
  - a refresh of the README and RUNNING.md;
  - a limitations list;
  - the demo script and rehearsal.

**Why it matters:** Evaluators judge what they can run and read. These items turn a working system into a finished, explainable project.

## Planning decisions

- **Scheduled cycles run inside the API process** (#184) instead of on a paid Render worker. A keep-alive ping during market hours stops the free instance from sleeping. Celery stays the default for local and Docker Compose runs.
- **The trading run uses AUTO** approval, so trades execute without a person present. At least one proposal is handled in REQUIRED mode in production to show the human-approval path.
- **Database migrations (#122) are time-boxed to week 1.** If they aren't merged by Friday, November 13, they move to *Known limitations*, so the production schema doesn't change during the trading run.
- **Users without their own AI key fall back to the server's key** (#191). A new setting, `LLM_SERVER_KEY_FALLBACK`, is on by default. Turning it off makes production require each user's own key, with no code change.

## Owners

*(Suggested at planning; each owner assigns themselves on the board.)*

| # | Story | Owner(s) |
|---|---|---|
| #184 | 2.3.4 Run scheduled cycles unattended in production | dhruvpatel0003, sandhya1631 |
| #185 | Bug: Cycles orphaned by an API restart block their agent | dhruvpatel0003 |
| #186 | Bug: AUTO cycles never save their final snapshot | jared |
| #180 | Chore: Confirm the cycle lock survives long sweeps on the deployed DB | sandhya1631 |
| #187 | Chore: Production deployment runbook and smoke check | sandhya1631 |
| #188 | 2.1.3 Choose the production strategy with a historical replay | dhruvpatel0003, sandhya1631 |
| #189 | 4.1.6 Select the agent's strategy and show it in the timeline | ssonare |
| #190 | 4.3.3 Production trading run with the chosen strategy | dhruvpatel0003, jared, sandhya1631, ssonare |
| #123 | Security: cryptographically verify `policy_token` in the gateway | jared |
| #161 | Bug: Kill switch before credentials on manual orders | ssonare |
| #160 | Bug: Report LLM unavailability as 503 | ssonare |
| #122 | Chore: Alembic database migrations (time-boxed to week 1) | dhruvpatel0003 |
| #191 | 0.2.7 Users connect their own OpenAI or Claude key | ssonare, jared |
| #100 | Chore: Integration-test tier and CI strategy | jared |
| #85 | 4.3.2 Complete final testing and documentation | dhruvpatel0003, jared, sandhya1631, ssonare |

## Suggested build order

The trading run depends on the production-readiness items, so they come first.

| When | What |
|---|---|
| Nov 10–12 | Start with #184, #185, #186 and #180. In parallel: #188 (replay comparison), #189, #123, #161, #160 and #122. |
| Fri Nov 13 | **Readiness gate.** The strategy is chosen (#188) and set (#189). Production runs scheduled cycles in `OBSERVE_ONLY` for a full session. The runbook's smoke check passes (#187). |
| Mon Nov 16 | **The trading run starts** in AUTO (#190). Changes to the trading path merge only outside 9:30–16:00 ET, because every merge to `main` redeploys Render. |
| Tue Nov 17 | Mid-sprint status. |
| Nov 16–23 | Production trading run. #191, #100 and #85 continue alongside it. #191 changes how every cycle gets its AI client, so it merges outside market hours, and the runbook's smoke check (#187) is run as soon as it deploys. |
| Mon Nov 23 | Demo rehearsal on production; the Production Trading Results page is published. |
| Tue Nov 24 | Final demo; end-sprint status. |

## Definition of done

- On the Vercel site, against the Render API and the Supabase database, the agent ran scheduled cycles with the chosen strategy for at least five trading days, and some of those cycles placed paper orders.
- Every order on the Alpaca paper account maps to an audited cycle (`client_order_id` = cycle id) or an audited manual order. No order bypassed the policies.
- The kill switch and a human approval were each demonstrated in production.
- Every Sprint 4 card is closed or explicitly moved to *Known limitations*, and the wiki has no dead links.

## Out of scope / known limitations

This is the final sprint, so these items are documented as limitations, not planned for later:
- Real-money trading, other brokers, and other asset classes.
- Optimizing returns. Success is a reliable loop, guardrails and an audit trail, not profit.
- Email delivery for password reset. The reset link is only written to the server log.
- A cap on total exposure across symbols. P-007 is per symbol by decision (#156).
- News, fundamentals and sentiment inputs, and provider-specific token counting (follow-ups listed in #174).
