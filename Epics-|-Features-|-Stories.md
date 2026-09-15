# Product Backlog — LLM Trading Agent

## Target Users

### The Aspiring Retail Investor
**Pain Point** — Wants to trade systematically but lacks coding knowledge or time to watch charts all day.
**Impact** — Can deploy a personalized, autonomous trading agent in a risk-free paper environment to test strategies without losing real savings.

### The Student & Academic Researcher
**Pain Point** — Studying algorithmic trading and LLM capabilities but hindered by complex broker infrastructure.
**Impact** — A plug-and-play platform to experiment with prompt strategies, agent tool calling, and deterministic guardrails.

### The Risk-Conscious Trader
**Pain Point** — Suffers from revenge trading and over-leveraging.
**Impact** — Hardcoded safety barriers that physically prevent impulsive, destructive orders from reaching the exchange.

---

## Epic 0: Project Setup

### Feature 0.1: Frontend Setup
**Description** — Scaffold the React + Recharts dashboard with routing, state management, and API client wiring.

- **US-0.1.1** — As a developer, I want a React project initialized with Recharts and a shared component library so that dashboard features can be built consistently.
- **US-0.1.2** — As a developer, I want the frontend wired to the backend API base URL via environment config so that dev, staging, and prod deployments work interchangeably.

### Feature 0.2: Backend Setup + Database
**Description** — Stand up the FastAPI service and PostgreSQL schema with SQLAlchemy models and migrations.

- **US-0.2.1** — As a developer, I want a FastAPI app with health checks, structured logging, and dependency injection scaffolding so that features can be added on a solid foundation.
- **US-0.2.2** — As a developer, I want PostgreSQL schemas and SQLAlchemy models for trades, equity, positions, and reasoning logs so that persistence is ready before feature work begins.

### Feature 0.3: CI/CD + AI Agent Configuration
**Description** — Configure GitHub Actions, Docker Compose, and Claude LLM credentials for reproducible builds and agent runs.

- **US-0.3.1** — As a developer, I want Docker Compose to spin up backend, database, and frontend with one command so that any contributor can run the full stack locally.
- **US-0.3.2** — As a developer, I want GitHub Actions to lint, test, and build containers on every PR so that regressions are caught before merge.
- **US-0.3.3** — As a developer, I want Claude API credentials managed via secrets so that the agent layer can call the LLM securely across environments.

---

## Epic 1: Deterministic Market & Broker Engine

### Feature 1.1: Market Data Ingestion & Technical Analysis
**Description** — Fetch price data and compute reproducible technical indicators for agent consumption.

- **US-1.1.1 — Fetch Candlestick Data** — As a trader, I want the system to pull OHLCV candlestick data for my watchlist symbols so that the agent always reasons on current market state.
- **US-1.1.2 — Deterministic Technical Indicator Calculation** — As a trader, I want RSI, SMA, and EMA calculated in pure Pandas code so that indicator values are reproducible and auditable across runs.

### Feature 1.2: Alpaca Broker Integration & Order Execution
**Description** — Connect to Alpaca paper accounts and route agent decisions through the broker API.

- **US-1.2.1 — Alpaca Paper Account Connection & Portfolio Polling** — As a trader, I want to link my Alpaca paper account and poll balances/positions on a schedule so that the dashboard and agent always see accurate account state.
- **US-1.2.2 — Order Placement & Execution Confirmation** — As a trader, I want the system to submit orders to Alpaca and confirm fill status so that agent decisions translate into recorded, verifiable trades.

---

## Epic 2: Agentic Reasoning & Tool Orchestration

### Feature 2.1: LLM Tool & Function Calling Interface
**Description** — Define the tool surface Claude can call and structure the prompt it receives each cycle.

- **US-2.1.1 — Tool Schema Definition & JSON Validation** — As a developer, I want a strict JSON schema for each tool the agent can call so that LLM outputs are validated and safely dispatched to backend functions.
- **US-2.1.2 — Market State Summarization & Prompt Construction** — As a developer, I want market data, indicators, and portfolio state compressed into a structured prompt so that the LLM receives consistent, token-efficient context.

### Feature 2.2: Agent Execution Loop & State Persistence
**Description** — Run the agent on a fixed cadence and persist every decision, prompt, and response.

- **US-2.2.1 — Scheduled Decision Execution Loop** — As a trader, I want Celery to trigger the agent every 5 or 15 minutes during market hours so that decisions are made continuously without manual intervention.

---

## Epic 3: Deterministic Safety Guardrails & Risk Management

### Feature 3.1: Pre-Trade Risk Validation Pipeline
**Description** — Enforce hardcoded checks between agent decision and broker submission to block unsafe orders.

- **US-3.1.1 — Maximum Capital Allocation Check** — As a risk-conscious trader, I want any order exceeding my per-position capital cap to be rejected before submission so that the agent cannot over-concentrate the portfolio.
- **US-3.1.2 — Out-of-Hours & Low-Cash Order Rejection** — As a risk-conscious trader, I want orders blocked when the market is closed or cash is insufficient so that invalid or destructive trades never reach the exchange.

---

## Epic 4: Operator Dashboard, Observability & Auditing

### Feature 4.1: Live Portfolio & Decision Feed
**Description** — Real-time UI showing portfolio state alongside the agent's reasoning stream.

- **US-4.1.1 — Real-Time Portfolio & Positions Table** — As a trader, I want a live table of positions, P&L, and account equity so that I can monitor exposure at a glance.
- **US-4.1.2 — Agent Reasoning & Audit Trail Timeline** — As a trader, I want a timeline of every agent decision with prompt, response, and outcome so that I can audit and debug the agent's behavior after the fact.