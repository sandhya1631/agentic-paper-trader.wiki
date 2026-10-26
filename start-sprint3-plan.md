# Sprint 3 Objectives

*Planning doc · Written October 25, 2026 · Milestone "Sprint 3" due November 10, 2026*

**Theme:** Finish all remaining frontend and backend baseline work — the application functions end-to-end.

## Sprint Goal

In Sprint 2 we built the safe execution path: the broker gateway, scheduled cycles, the hard safety policies, the global kill switch, and human approval. Most of that backend is now built and merged. This sprint we make the system **usable end-to-end by a person**: we fill the last backend wiring gaps, then build the frontend screens that let an operator sign in, watch the agent reason, see the policies, approve or reject a trade, and review the result. By the end of Sprint 3 the full workflow:
sign-in → market data → LLM proposal → policies → approval → paper order → audit — runs through the UI, not just the test suite. We keep the three-layer separation intact: the model only proposes, deterministic code decides, and the UI only observes and triggers.

## Objectives

We've grouped this sprint's ten items into five themes.

### Backend Foundations for Review (#119, #121, #69)
**Goal:** Give the UI something complete and queryable to read. We will add the missing `GET /agent/cycles` list endpoint (#119) that the dashboard, timeline, and audit screens all need, evaluate and persist a policy decision for **every** cycle (#121) so the record isn't empty for non-AUTO cycles, and finish persisting the complete agent-cycle state (#69) — trigger, snapshot, prompt, proposal, policies, approval, broker result, and failure reason.
**Why it matters:** The audit trail is the product's promise of transparency. Everything the operator sees downstream is only as good as what the **Execution & Reasoning layers** persist — so these foundations come first.

### Operator Dashboard & Visibility (#79, #81)
**Goal:** Make the agent's state and decisions visible. We will build the dashboard showing account summary, positions, open orders, equity, buying power, daily P/L, agent state, and cycle history (#79), and a decision timeline that expands to show each cycle's trigger, action, snapshot indicators, per-policy PASS/FAIL/NA with evidence, approval, and broker outcome (#81).
**Why it matters:** This is the first time a human can actually *see* what the agent is doing. It is pure presentation over the trusted, persisted record — the UI observes, it never decides.

### Operator Control & Approval (#34, #72, #120)
**Goal:** Put the operator in the loop and in control. We will finish the global kill switch (#72) — reason capture and audit of each toggle on top of the enforcement that already blocks orders — surface a "Trigger Now" button and a kill-switch control in the UI (#34), and build the pending-approvals screen (#120) where an operator reviews a parked proposal with its policy evidence and expiry, then approves or rejects it.
**Why it matters:** The approval gate and the kill switch are the deliberate human controls in the **Execution & Safety layer**. The workflow cannot be demonstrated end-to-end until an operator can drive and halt it from the UI.

### Safety Proof (#78)
**Goal:** Prove the safety boundary holds. We will build one consolidated illegal-order test suite that drives each category — allocation, cash, market hours, stale data, duplicates, limits, and the kill switch — through the real production path and asserts that a rejected order makes **zero** broker calls.
**Why it matters:** Safety is the whole point of the architecture. A single suite that exercises the live path (not isolated units) is the proof that a structurally valid but unsafe order never reaches the broker.

### End-to-End Integration (#84)
**Goal:** Tie it all together. We will wire the real screens into one demonstrable journey — sign-in through market data, LLM proposal, policies, approval, paper order, and audit result — and confirm the full stack comes up and talks to itself (CORS, auth token, base URL) for the capstone demo.
**Why it matters:** This objective *is* the sprint goal made concrete: it's the acceptance test that the baseline application actually functions end-to-end for a user.

## Owners

| # | Story | Owner(s) |
|---|---|---|
| #119 | Backend: `GET /agent/cycles` list endpoint | ssonare |
| #121 | Backend: evaluate and persist a policy decision per cycle | dhruvpatel0003 |
| #69 | 2.3.3 Persist complete agent-cycle state | dhruvpatel0003, ssonare |
| #79 | 4.1.1 Display account summary, positions and open orders | dhruvpatel0003, sandhya1631, ssonare |
| #81 | 4.2.1 Decision timeline and detailed policy evidence | ssonare |
| #34 | 4.1.3 Manual Trigger & Kill Switch (UI) | sandhya1631 |
| #72 | 3.2.1 Implementation of global kill switch | sandhya1631, ssonare |
| #120 | Frontend: pending-approvals review screen | sandhya1631 |
| #78 | 3.3.3 Create the illegal-order test suite | dhruvpatel0003, ssonare |
| #84 | 4.3.1 Complete the end-to-end workflow | dhruvpatel0003, jared, sandhya1631, ssonare |

## Suggested build order

The backend foundations unblock everything else, so sequence matters: **#119** and **#121** first (then **#69** completes), which lets **#79** and **#81** consume real data; **#34** and **#120** add the operator actions; **#84** assembles and verifies the whole journey; **#72** and **#78** (safety completion) run in parallel.

## Out of scope / planned later

Refinement, optimization, and feature improvements are Sprint 4: searchable/filterable audit history (#82), expanded integration-test coverage and CI strategy (#100), Alembic database migrations (#122), cryptographic `policy_token` verification in the gateway (#123), and final testing + documentation for evaluation (#85). Sprint 3 stays focused on making the baseline application function end-to-end so that Sprint 4 has a complete, working system to harden and polish.
