# Project Overview
Agentic Paper Trader is an autonomous software engineering framework that connects a Large Language Model (LLM) to a paper trading sandbox (Alpaca) through deterministic tool calling, hardcoded safety guardrails, and full audit logging. Rather than focusing on generating trading profit, the project is centered on applied software engineering: building a reliable agent orchestration layer, safe tool-calling execution, and an observable full-stack system around it.

### Project vision
Our vision is a fully autonomous trading agent capable of ingesting live market data, reasoning about complex multi-factor trading strategies, and independently managing a portfolio across many asset types and market conditions with minimal human oversight — while remaining fully transparent and auditable in every decision it makes.

### Project Scope 
For this semester, the scope is narrowed to a single-broker MVP built around the Alpaca Paper Trading API. The system will:
- Ingest live OHLCV market data and compute deterministic technical indicators (RSI, SMA, MACD, ATR, relative volume and a trend regime)
- Use an LLM to reason over that data and propose Buy/Sell/Hold decisions as structured, schema-validated JSON
- Enforce hardcoded risk guardrails (cash checks, max position limits) before any trade executes
- Execute approved trades against the Alpaca paper sandbox
- Log every decision, rationale, and trade to a PostgreSQL audit trail
- Display live portfolio performance and agent reasoning on a Next.js + Tailwind web dashboard

## See it run

https://github.com/user-attachments/assets/c35f145a-16d3-4540-bbfa-9b1f69a27bde

*December 1, 2026, 9:36 AM ET, filmed live on a local copy of the app (not the deployed site). The scheduled agent decides each of 15 stocks with Claude Sonnet 5.5; three BUYs pass every risk policy and go to Alpaca (paper). Full results: [Business-Day Run Results](../wiki/Business-Day-Run-Results).*

Every screenshot and video on this wiki is collected, labeled, in the [Media Gallery](../wiki/Media-Gallery).

## Roles
- Project Lead: Sandhya
- Project Manager: Sandhya
- Architect / Tech lead: Dhruv
- Developers: Samruddhi, Sandhya, Dhruv
- DevOps / Automation:  Dhruv, Samruddhi
- Test Engineer: Jared 
- UX Designer: Dhruv
- Requirements Engineer: Jared 


## Project Risks
- Defining "success" is subjective — a short-term loss can still be a good long-term decision, so trade outcomes alone won't be a fair measure of the project's success
- A single semester (~3.5 months) isn't enough time to meaningfully evaluate real trading performance
- Choosing a smaller/local LLM risks weaker reasoning and tool-calling accuracy; a cloud LLM adds ongoing cost
- Testing against historical market data can distort results if that data overlaps with the model's own training
- The project depends on third-party APIs (Alpaca, market data feeds) that could introduce rate limits or downtime
- Streaming live data directly into the LLM risks flooding its context window; must rely on periodic polling instead
- Incorrect or malformed tool calls from the LLM could trigger invalid or unintended trades
- Allowing too much user customization of agent behavior could expand scope beyond what's achievable this semester

## Assumptions 
- The project will integrate with a single paper trading platform (Alpaca) rather than multiple brokers
- Live market data will be available throughout the semester via Alpaca/Polygon/yfinance at no significant cost *(in practice: Alpaca's market-data API, IEX feed)*
- A cloud-hosted LLM will be used for reliable structured tool-calling and low latency *(in practice: the code default is a local Ollama model, and Anthropic Claude (#154) is the tested cloud option, used for the Dec 1 run. The code also supports OpenAI, which has been out of the tested scope since Nov 30, although the deployed backend still runs OpenAI's `gpt-4o-mini`.)*
- The agent will run on a scheduled polling cycle (e.g., every 5–15 minutes) rather than continuous real-time streaming
- Success will be measured by functionality delivered (working agent loop, guardrails, dashboard, audit trail) rather than trading profitability
- All trades will run against a simulated paper account — no real funds are involved
- Risk guardrails will be deterministic/hardcoded rather than left to LLM judgment