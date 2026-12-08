# Testing Results

*Updated December 1, 2026. Every number here comes from a GitHub Actions log or an issue comment. How each kind of test works: [Testing Plans](../wiki/testing-plans).*

## Latest CI on `main` (December 1, 2026)

Commit `8ab332e`, the merge of PR #231 (Alembic migrations, #122), pushed at 4:16 PM ET. Every workflow passed ([CI run](https://github.com/sandhya1631/agentic-paper-trader/actions/runs/46746957024)):

| Workflow | Job | Result |
|---|---|---|
| CI Pipeline | Backend CI (Tests & Lint) | Success. `alembic upgrade head` and `alembic check` passed, then **732 passed**, 9 deselected (the live integration tests); backend coverage 88 % |
| CI Pipeline | Frontend CI (Typecheck & Build) | Success. ESLint, `tsc`, Vitest **400 tests in 41 files passed**, `next build` |
| Lint | Ruff (Python lint), mypy (Python type check) | Success |
| CD Pipeline (Docker Publish) | Build & Push Docker Images | Success |

The two merges before it, #230 and #228 on November 30, also passed all three workflows.

## Live integration tier (#100, closed November 30)

Run by hand on November 30, after the close, on `main` @ `fb4e27b` with `LLM_PROVIDER=anthropic` and `ANTHROPIC_MODEL=claude-sonnet-5-5`, on an isolated test database (#100's closing comment):

| Test | Result |
|---|---|
| `test_live_alpaca.py`: account and clock, positions and open orders, latest bars | 3/3 passed |
| `test_live_cycle.py`: `run_agent_cycle` end to end with real bars, the real paper account and Claude; OBSERVE_ONLY, nothing submitted | Passed |
| `test_live_llm.py[anthropic]`: a real call returns a schema-valid `DecisionProposal` | Passed |
| `test_live_order_roundtrip.py`: 1-share limit BUY at half the price through the real gateway with #228's signed policy token, deduplicated on resubmit, cancelled and reconciled `CANCELED` | Passed; no open orders left |
| Ollama case | Skipped: Ollama wasn't running |
| OpenAI case | Skipped: OpenAI is out of scope |

Earlier runs: the read-only Alpaca tests, a live Ollama call and the order round trip passed on November 17. In CI, the "Integration Tests" workflow ran once by hand on November 18 and passed with all 9 live tests skipped, as designed when no service is opted in. Its nightly runs from November 19 to 28 were all skipped, because no `INTEGRATION_*` repository variable is set.

## Production smoke check (#187, closed December 1)

Sandhya ran `backend/scripts/smoke_check.py` against production by following `docs/deployment.md`. All three checks passed: `/health` reports `env = production`, the database answers, and the LLM is reachable (OpenAI, `gpt-4o-mini`). She also confirmed `SCHEDULER_EXECUTOR=inline` on Render. Follow-up: production still runs OpenAI, which is out of scope; moving it to Claude is a Render settings change.

## Business-day run (December 1, 2026)

One full trading day on a local copy of the app frozen at `fb4e27b`, with Claude Sonnet 5.5 on the user's own key, strategy S-003, 15 stocks, AUTO mode every 15 minutes and a daily cap of 60 orders:

- **25 sweeps**, 9:36 AM to 3:53 PM; the 10:06 sweep was lost to a local outage.
- **375 decisions:** 304 HOLD, 61 BUY proposals (53 allowed) and 10 SELL proposals (7 allowed).
- **60 orders** (53 buys, 7 sells), all filled.
- **1 human approval** (SELL 5 META, in REQUIRED mode) and **11 policy denials**, all by P-012 after the 60th order.
- **0 failed cycles.**

Details and the recordings: [Business-Day Run Results](../wiki/Business-Day-Run-Results). The multi-day run on the deployed site (#190) was not done: #190 was closed as not planned on Dec 8, and this local day is the project's trading-run evidence.
