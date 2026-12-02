# Architecture Diagrams

This page documents the container architecture, backend components, deployment environment, and agent decision sequence for the Agentic Paper Trader.

---
## 1. C4 Level 1: System Context Diagram

The System Context Diagram presents the highest-level view of the Agentic Paper Trader. It shows the people who use the system and the external software systems with which it communicates. Internal implementation components such as FastAPI, Next.js, PostgreSQL, Redis, and Celery are intentionally excluded from this level.

```mermaid
flowchart LR
    Operator["Operator<br/>[Person]<br/>Configures the trading agent,<br/>monitors activity and controls execution"]

    Auditor["Auditor<br/>[Person]<br/>Reviews decisions, policy results,<br/>orders and audit history"]

    APT["Agentic Paper Trader<br/>[Software System]<br/>Uses live market data and an LLM<br/>to propose paper trades, enforce<br/>deterministic risk policies and<br/>execute approved orders"]

    Alpaca["Alpaca<br/>[External Software System]<br/>Provides market data, account information<br/>and paper-trading operations"]

    LLM["LLM Provider<br/>[External Software System]<br/>Local Ollama model (default)<br/>or Anthropic Claude<br/>(OpenAI: supported, untested).<br/>Evaluates bounded market context<br/>and returns a structured DecisionProposal"]

    GitHubActions["GitHub Actions<br/>[External Supporting System]<br/>Runs linting, type checks,<br/>automated tests and container builds"]

    Operator -->|"Configures agents, triggers cycles,<br/>reviews results and activates kill switch"| APT

    Auditor -->|"Reviews snapshots, decisions,<br/>policy evidence and order history"| APT

    APT -->|"Requests market clock, bars,<br/>balances, positions and orders"| Alpaca

    Alpaca -->|"Returns market data,<br/>account state and order status"| APT

    APT -->|"Submits paper orders<br/>(agent orders only after policy approval)"| Alpaca

    APT -->|"Sends bounded AgentContext<br/>without broker credentials"| LLM

    LLM -->|"Returns structured<br/>BUY, SELL or HOLD proposal"| APT

    GitHubActions -->|"Validates proposed<br/>software changes"| APT

    classDef person fill:#12304a,color:#ffffff,stroke:#12304a,stroke-width:2px
    classDef system fill:#2878b5,color:#ffffff,stroke:#12304a,stroke-width:3px
    classDef external fill:#eeeeee,color:#17232d,stroke:#667681,stroke-width:2px
    classDef supporting fill:#eef0ff,color:#17232d,stroke:#6554c0,stroke-width:2px

    class Operator,Auditor person
    class APT system
    class Alpaca,LLM external
    class GitHubActions supporting
```

### Diagram Elements

| Element | C4 Type | Responsibility |
|---|---|---|
| Operator | Person | Configures the agent, triggers cycles, reviews results and controls execution |
| Auditor | Person | Reviews decision history, policy evidence, orders and audit records |
| Agentic Paper Trader | Software System | Produces trade proposals, applies risk policies and coordinates approved paper orders |
| Alpaca | External Software System | Provides live market data, account information and paper-trading operations |
| LLM Provider (Ollama by default, or Claude) | External Software System | Returns a structured `BUY`, `SELL`, or `HOLD` proposal. OpenAI is still supported in code and is production's current provider, but it is out of scope and untested |
| GitHub Actions | External Supporting System | Runs automated validation for software changes |

### Relationship and Color Legend

- **Dark blue:** Human actor
- **Blue:** Agentic Paper Trader system being developed
- **Gray:** External runtime system
- **Purple:** External development-support system
- **Arrow direction:** Direction of the request or information exchange
- **Arrow label:** Describes the information or operation exchanged

### System Boundary

The Agentic Paper Trader is treated as one complete software system at C4 Level 1. Its internal applications and data stores are shown separately in the C4 Level 2 Container Diagram.

The LLM cannot submit orders directly. It only returns a structured proposal to the Agentic Paper Trader. The system applies deterministic risk policies before sending any agent order to the Alpaca Paper Trading API. (An operator's clearly labeled manual order ticket is a separate human override: the kill switch still blocks it, but it does not run the risk policies.)

## 2. C4 Level 2: Container Diagram

```mermaid
flowchart LR
    Operator["Operator<br/>[Person]<br/>Configures and monitors the agent"]

    Auditor["Auditor<br/>[Person]<br/>Reviews decisions, policies<br/>and order history"]

    subgraph APT["Agentic Paper Trader - System Boundary"]
        Web["Web Application<br/>[Next.js Container]<br/>Dashboard (equity chart, holdings,<br/>closed positions, trade history),<br/>market charts, positions, approvals,<br/>audit trail, settings and controls"]

        API["API Application<br/>[FastAPI Container]<br/>Authentication, REST API,<br/>manual cycles, approvals, replay,<br/>portfolio and order history"]

        Worker["Agent Worker<br/>Runs market analysis, agent reasoning<br/>and execution cycles. Each tick first<br/>refreshes open orders' fills (#215)"]

        Scheduler["Scheduler<br/>[APScheduler, inside the API process]<br/>Starts each agent's cycle on its<br/>interval (default 15 minutes): queued for<br/>the worker, or run in the API (inline)"]

        DB[("PostgreSQL<br/>[Database Container]<br/>Users, configuration, snapshots,<br/>decisions, policies, orders and audit,<br/>encrypted Alpaca and AI provider keys")]

        Redis[("Redis<br/>[Data Store Container]<br/>Celery task queue and<br/>scheduler de-dup keys<br/>(optional in inline mode)")]
    end

    Alpaca["Alpaca<br/>[External System]<br/>Market Data API and<br/>Paper Trading API"]

    LLM["LLM Provider<br/>[External System]<br/>Ollama on the host (default)<br/>or Claude (OpenAI: supported,<br/>untested). Returns a structured<br/>DecisionProposal"]

    Operator -->|"Uses through HTTPS"| Web
    Auditor -->|"Reviews audit information through HTTPS"| Web

    Web -->|"REST API (polled for live updates)"| API

    API -->|"Manual cycles, approvals, account views,<br/>portfolio and order history (#229)<br/>and the manual order ticket"| Alpaca
    API -->|"Manual cycles, replay, health probe<br/>(and scheduled cycles in inline mode)"| LLM
    Scheduler -->|"Queues scheduled cycle task<br/>(once per interval)"| Redis
    Redis -->|"Delivers cycle task"| Worker

    API -->|"Reads and writes configuration"| DB
    API -->|"Reads portfolio and audit data"| DB
    Worker -->|"Stores snapshots, decisions and audit events"| DB

    Worker -->|"Requests bars, clock and account state"| Alpaca
    Alpaca -->|"Returns market and account information"| Worker

    Worker -->|"Submits approved paper orders only<br/>(valid policy token, #123)"| Alpaca
    Alpaca -->|"Returns order status and fills"| Worker

    Worker -->|"Sends bounded AgentContext<br/>(with the owner's own AI key<br/>if connected, else the server's)"| LLM
    LLM -->|"Returns BUY, SELL or HOLD proposal"| Worker

    classDef person fill:#12304a,color:#ffffff,stroke:#12304a,stroke-width:2px
    classDef application fill:#ddf3fa,color:#17232d,stroke:#2878b5,stroke-width:2px
    classDef worker fill:#e4f5f0,color:#17232d,stroke:#138a80,stroke-width:2px
    classDef datastore fill:#f5f8fa,color:#17232d,stroke:#e98a25,stroke-width:2px
    classDef external fill:#eeeeee,color:#17232d,stroke:#667681,stroke-width:2px

    class Operator,Auditor person
    class Web,API application
    class Worker,Scheduler worker
    class DB,Redis datastore
    class Alpaca,LLM external
```

### Container Responsibilities

| Container | Technology | Responsibility |
|---|---|---|
| Web Application | Next.js 15.x | Dashboard (equity chart, holdings, closed positions and trade history; #226), market charts, positions, approvals, audit trail, settings and controls |
| API Application | FastAPI (≥ 0.115, unpinned) | Authentication, authorization, configuration (including each user's encrypted Alpaca and AI provider keys, #191), manual cycles, approvals, replay (OPERATOR/ADMIN), the read-only portfolio and order history (`GET /api/v1/broker/portfolio/history`, `GET /api/v1/broker/orders/history`, #229), the manual order ticket and the in-process scheduler (which also runs the scheduled cycles in inline mode). Its container applies `alembic upgrade head` before it starts (#122) |
| Agent Worker | Celery 5.x | Market analysis, LLM proposals, policy validation and broker coordination; each tick first refreshes the fills of unfinished orders from Alpaca (#215) (in inline mode this runs inside the API process instead) |
| Scheduler | APScheduler 3.x (inside the API process) | Starts each agent's scheduled cycles (default every 15 minutes): queues them for the worker (`SCHEDULER_EXECUTOR=celery`, the default) or runs them in the API process (`inline`) |
| PostgreSQL | PostgreSQL 16 (Compose) / 17 (Supabase) | Authoritative application and audit database; also holds each agent's cycle lock (a Postgres advisory lock). Its schema is managed by Alembic migrations (#122) |
| Redis | Redis 7.x | Celery queue and scheduler de-dup keys; optional in inline mode (the scheduler log is then kept in memory) |
| Alpaca | External API | Market data and paper-broker operations |
| LLM Provider | Ollama on the host (default) or the Anthropic (Claude) API | Structured decision proposals. A cycle uses its agent owner's own Claude or OpenAI key if one is connected, else the server's LLM while `LLM_SERVER_KEY_FALLBACK` is on (#191). OpenAI is still supported in code and is production's current provider, but it is out of scope and untested |

**Inline mode (chosen for production).** Render's free tier has no background worker, so production runs with `SCHEDULER_EXECUTOR=inline` (#184; confirmed on Render, Dec 1): the API process runs each scheduled cycle itself, taking over the Agent Worker's responsibilities above. Local and Docker Compose runs keep the Celery worker.

---

## 3. C4 Level 3: Backend Component Diagram

```mermaid
flowchart LR
    Dashboard["Web Application<br/>Next.js Dashboard"]

    subgraph Backend["FastAPI API and Agent Worker - Backend Boundary"]
        ControlAPI["Control API<br/>[Component]<br/>Authentication, settings<br/>(Alpaca and AI provider keys),<br/>trigger, approval and kill switch"]

        Scheduler["Scheduler<br/>[Component]<br/>APScheduler tick: runs in the API<br/>process (inline) or the Celery worker"]

        Orchestrator["Agent Orchestrator<br/>[Component]<br/>Coordinates the complete<br/>decision-cycle state machine,<br/>picks the strategy prompt and<br/>recovers interrupted cycles<br/>(EXECUTING only after 600 s, #211)"]

        MarketService["Market Service<br/>[Component]<br/>Retrieves bars, clock,<br/>account state, positions and orders"]

        IndicatorService["Indicator Service<br/>[Component]<br/>Calculates RSI-14, SMA-20/50,<br/>MACD, ATR-14, relative volume<br/>and the trend regime"]

        ContextBuilder["Context Builder<br/>[Component]<br/>Creates a versioned and<br/>token-bounded AgentContext"]

        LLMAdapter["LLM Adapter<br/>[Component]<br/>Calls the model with the agent<br/>owner's own AI key if connected,<br/>else the server's LLM<br/>(LLM_SERVER_KEY_FALLBACK, #191),<br/>and validates structured output"]

        PolicyEngine["Policy Engine<br/>[Component]<br/>Evaluates deterministic<br/>risk policies P-001 to P-012"]

        ApprovalService["Approval Service<br/>[Component]<br/>Manages optional operator<br/>approval and expiration"]

        BrokerGateway["Broker Gateway and Reconciler<br/>[Component]<br/>Verifies the policy token (HMAC,<br/>at most 60 s old, #123), re-checks<br/>the kill switch, de-duplicates on<br/>client_order_id, submits and<br/>reconciles Alpaca paper orders"]

        Repository["Repositories<br/>[Component]<br/>Transactional persistence of cycles,<br/>decisions, orders and audit events"]
    end

    Database[("PostgreSQL<br/>Authoritative Database")]

    Alpaca["Alpaca APIs<br/>Market Data and Paper Trading"]

    LLM["LLM Provider<br/>Ollama (default) or Claude<br/>(OpenAI: supported, untested)"]

    Dashboard -->|"Authenticated API request"| ControlAPI
    ControlAPI -->|"Trigger, configure or approve"| Orchestrator
    ControlAPI -->|"Read-only account, positions,<br/>portfolio and order history (#229),<br/>and the manual order ticket (kill switch only)"| Alpaca

    Scheduler -->|"Watchlist sweep per tick<br/>(skipped: kill switch, market closed,<br/>agent busy)"| Orchestrator
    Scheduler -->|"Refresh unfinished orders<br/>every tick, even when it skips (#215)"| BrokerGateway

    Orchestrator -->|"Request authoritative state"| MarketService

    MarketService -->|"Request bars, clock, account,<br/>positions and orders"| Alpaca
    Alpaca -->|"Return market and account data"| MarketService

    MarketService -->|"Validated completed bars"| IndicatorService
    IndicatorService -->|"Indicator values and regime"| ContextBuilder
    MarketService -->|"Live account, positions<br/>and open orders"| PolicyEngine
    MarketService -->|"Live account, positions,<br/>open orders and clock"| ContextBuilder

    ContextBuilder -->|"Versioned AgentContext"| LLMAdapter

    LLMAdapter -->|"Structured model request"| LLM
    LLM -->|"DecisionProposal"| LLMAdapter

    LLMAdapter -->|"Schema-validated proposal"| Orchestrator

    Orchestrator -->|"Proposal and authoritative state"| PolicyEngine

    Orchestrator -->|"BUY/SELL in REQUIRED mode,<br/>with a policy preview"| ApprovalService
    PolicyEngine -->|"ALLOW: ApprovedOrder<br/>(AUTO, or after approval)"| BrokerGateway
    PolicyEngine -->|"Denied proposal and policy evidence"| Repository

    ApprovalService -->|"Approved: binding<br/>policy re-check"| PolicyEngine
    ApprovalService -->|"Rejected or expired decision"| Repository

    BrokerGateway -->|"Approved paper order only<br/>(valid policy token)"| Alpaca
    Alpaca -->|"Order ID, status and fills"| BrokerGateway

    Orchestrator -->|"Cycle state transitions"| Repository
    BrokerGateway -->|"Order result"| Repository

    Repository -->|"SQL transaction"| Database

    classDef interface fill:#ddf3fa,color:#17232d,stroke:#2878b5,stroke-width:2px
    classDef control fill:#ddf3fa,color:#17232d,stroke:#2878b5,stroke-width:2px
    classDef orchestration fill:#e4f5f0,color:#17232d,stroke:#138a80,stroke-width:2px
    classDef policy fill:#fff1de,color:#17232d,stroke:#e98a25,stroke-width:2px
    classDef execution fill:#fbe7e5,color:#17232d,stroke:#c84b41,stroke-width:2px
    classDef datastore fill:#f5f8fa,color:#17232d,stroke:#667681,stroke-width:2px
    classDef external fill:#eeeeee,color:#17232d,stroke:#667681,stroke-width:2px

    class Dashboard interface
    class ControlAPI,MarketService,IndicatorService,ContextBuilder,Repository control
    class Orchestrator,Scheduler orchestration
    class LLMAdapter,PolicyEngine,ApprovalService policy
    class BrokerGateway execution
    class Database datastore
    class Alpaca,LLM external
```

### Components and Code Modules

The component names above are logical. There is no single repository or market-service module: each module persists through SQLAlchemy directly. All paths are under `backend/app/`.

| Component | Modules |
|---|---|
| Control API | `*/router.py` (for example `agent/router.py`, `broker/router.py`, `accounts/router.py`) |
| Scheduler | `agent/scheduler.py`, `agent/tasks.py` |
| Agent Orchestrator | `agent/orchestrator.py` |
| Market Service | `market_data/alpaca_client.py` (bars), `broker/alpaca.py` and `agent/live_context.py` (account, positions, orders), `risk/market_hours.py` (clock) |
| Indicator Service | `market_data/indicators.py` |
| Context Builder | `agent/context.py`, `agent/prompt.py` |
| LLM Adapter | `llm/*`, `accounts/llm_keys.py` (users' own AI keys), `agent/tool_validation.py` |
| Policy Engine | `risk/policies.py` |
| Approval Service | `agent/approval.py` |
| Broker Gateway and Reconciler | `broker/gateway.py`, `broker/reconcile.py` |
| Repositories | `db/` (models and sessions), `audit.py` |

Each tick, the Scheduler first refreshes the fills of unfinished orders from Alpaca for every enabled agent with an OPERATOR or ADMIN owner (#215), even when the tick then skips because the kill switch is on or the market is closed; each sweep repeats this for its own agent before it starts.

### Safety Boundary

The LLM cannot communicate directly with the Broker Gateway.

Every executable proposal must pass through:

1. Schema validation
2. Agent Orchestrator
3. Deterministic Policy Engine
4. Human approval in REQUIRED mode (the default), followed by a binding policy re-check
5. Policy-token verification: the gateway recomputes the token's HMAC for this exact order and refuses a forged or stale one (#123)
6. Final kill-switch and account-state validation
7. Broker Gateway

Only an `ApprovedOrder` carrying a valid policy token can reach Alpaca Paper Trading from the agent path. The one exception is an operator's clearly labeled manual order ticket, a human override that the kill switch still blocks but that skips the risk policies.

The LLM's context carries market data, indicators and the real paper account (cash, equity, positions, open orders and market status), read with the user's own keys but never containing them. If the account can't be read, the context marks it `UNAVAILABLE` and the prompt tells the model to HOLD. The Policy Engine re-reads the account itself before any order, so a wrong or stale context can never loosen a policy.

---

## 4. Deployment Diagram

```mermaid
flowchart LR
    Browser["User Browser<br/>Runs the Next.js client"]

    subgraph DockerHost["Docker Compose Host / Course VM"]
        Frontend["Frontend Container<br/>Next.js 15.x<br/>Port 3000"]

        API["API Container<br/>FastAPI + APScheduler<br/>Port 8000"]

        Worker["Worker Container<br/>Celery 5.x<br/>Agent decision cycles<br/>and fill refresh"]

        Postgres[("PostgreSQL Container<br/>PostgreSQL 16<br/>Persistent volume")]

        Redis[("Redis Container<br/>Redis 7.x<br/>Queue and de-dup keys")]
    end

    Alpaca["Alpaca Cloud<br/>Market Data API and<br/>Paper Trading API"]

    ModelProvider["LLM Provider<br/>Ollama on the host (default)<br/>or the Anthropic HTTPS API<br/>(OpenAI: supported, untested)"]

    GitHubActions["GitHub Actions<br/>Linting, type checks,<br/>tests and builds"]

    Browser -->|"HTTPS"| Frontend
    Frontend -->|"REST API"| API

    API -->|"Publish scheduled task<br/>(in-process APScheduler)"| Redis
    API -->|"HTTPS manual cycles,<br/>approvals, account views,<br/>portfolio and order history"| Alpaca
    API -->|"Manual cycles, replay<br/>and health probe"| ModelProvider
    Redis -->|"Deliver cycle task"| Worker

    API -->|"Async SQL"| Postgres
    Worker -->|"Async SQL and audit records"| Postgres
    API -.->|"alembic upgrade head<br/>at container start (#122)"| Postgres
    Worker -.->|"alembic upgrade head<br/>at container start (#122)"| Postgres

    Worker -->|"HTTPS market and account requests"| Alpaca
    Worker -->|"HTTPS approved paper orders"| Alpaca

    Worker -->|"HTTPS bounded AgentContext"| ModelProvider
    ModelProvider -->|"Structured DecisionProposal"| Worker

    GitHubActions -->|"Build and validate"| Frontend
    GitHubActions -->|"Build and validate"| API
    GitHubActions -->|"Build and validate"| Worker

    classDef client fill:#ddf3fa,color:#17232d,stroke:#2878b5,stroke-width:2px
    classDef application fill:#ddf3fa,color:#17232d,stroke:#2878b5,stroke-width:2px
    classDef worker fill:#e4f5f0,color:#17232d,stroke:#138a80,stroke-width:2px
    classDef datastore fill:#f5f8fa,color:#17232d,stroke:#e98a25,stroke-width:2px
    classDef external fill:#eeeeee,color:#17232d,stroke:#667681,stroke-width:2px
    classDef cicd fill:#eef0ff,color:#17232d,stroke:#6554c0,stroke-width:2px

    class Browser client
    class Frontend,API application
    class Worker worker
    class Postgres,Redis datastore
    class Alpaca,ModelProvider external
    class GitHubActions cicd
```

### Deployment Notes

- The course MVP runs with Docker Compose.
- It may run on a developer computer or one course VM.
- PostgreSQL uses a persistent Docker volume.
- Redis is temporary infrastructure and is not the authoritative record.
- External communication uses HTTPS.
- Alpaca credentials are available only to trusted backend components.
- Ollama runs on the Docker host (containers reach it via `host.docker.internal`), not as a Compose service.
- Both backend containers start through `backend/entrypoint.sh` (the image's `ENTRYPOINT`, which Render's image uses too), which applies `alembic upgrade head` (#122) before uvicorn or the Celery worker starts; a failed migration stops the container before it serves. CI runs `alembic upgrade head` and `alembic check`.
- The cloud deployment runs the frontend on Vercel, the backend on Render and the database on Supabase. Render and Vercel redeploy on every merge to `main`; CD pushes Docker images to GHCR.
- The cloud deployment has no Worker container. It runs the API with `SCHEDULER_EXECUTOR=inline` (#184; confirmed on Render, Dec 1), so scheduled cycles run in the API process and Redis is optional. Render's free tier sleeps after about 15 minutes without requests, so `.github/workflows/keep-alive.yml` pings `/health` every 10 minutes during market hours on weekdays. See [Deployment & Operations](Deployment-&-Operations).
- Kubernetes and real-money infrastructure are outside the MVP scope.

### Production Deployment

```mermaid
flowchart LR
    Browser["User Browser<br/>Runs the Next.js client"]

    subgraph VercelHost["Vercel"]
        Frontend["Frontend<br/>Next.js 15.x"]
    end

    subgraph RenderHost["Render (free tier, Docker)"]
        API["API Service<br/>FastAPI + APScheduler<br/>SCHEDULER_EXECUTOR=inline:<br/>scheduled ticks run in the API<br/>process, no worker container"]
    end

    subgraph SupabaseHost["Supabase"]
        Postgres[("PostgreSQL 17<br/>through the Supavisor pooler")]
    end

    Alpaca["Alpaca Cloud<br/>Market Data API and<br/>Paper Trading API"]

    ModelProvider["LLM Provider<br/>OpenAI gpt-4o-mini today<br/>(moving to Claude is a follow-up)<br/>or a user's own AI key"]

    GitHubMain["GitHub main branch<br/>Every merge redeploys<br/>Render and Vercel"]

    KeepAlive["GitHub Actions keep-alive<br/>GET /health every 10 minutes,<br/>13-21 UTC on weekdays"]

    CD["GitHub Actions CD<br/>Publishes Docker images"]

    GHCR["GitHub Container Registry<br/>Images only, not deployed"]

    Browser -->|"HTTPS"| Frontend
    Frontend -->|"REST API called from the browser<br/>(CORS allows the Vercel origin)"| API

    API -->|"Async SQL<br/>(the entrypoint runs<br/>alembic upgrade head at start)"| Postgres
    API -->|"HTTPS market data, account,<br/>clock and approved paper orders"| Alpaca
    API -->|"HTTPS bounded AgentContext"| ModelProvider

    GitHubMain -->|"Auto-deploy"| Frontend
    GitHubMain -->|"Auto-deploy"| API
    KeepAlive -->|"Keeps the free instance awake"| API
    CD -->|"Push images"| GHCR

    classDef client fill:#ddf3fa,color:#17232d,stroke:#2878b5,stroke-width:2px
    classDef application fill:#ddf3fa,color:#17232d,stroke:#2878b5,stroke-width:2px
    classDef datastore fill:#f5f8fa,color:#17232d,stroke:#e98a25,stroke-width:2px
    classDef external fill:#eeeeee,color:#17232d,stroke:#667681,stroke-width:2px
    classDef cicd fill:#eef0ff,color:#17232d,stroke:#6554c0,stroke-width:2px

    class Browser client
    class Frontend,API application
    class Postgres datastore
    class Alpaca,ModelProvider external
    class GitHubMain,KeepAlive,CD,GHCR cicd
```

- Production is Vercel (frontend) → Render (backend API, Docker, free tier) → Supabase (Postgres 17, through the Supavisor pooler; the pooler mode is still to confirm, #180).
- Render runs a single API service with `SCHEDULER_EXECUTOR=inline` (confirmed Dec 1, #187): APScheduler ticks, the watchlist sweeps and the fill refresh all run in the API process.
- The image's entrypoint runs `alembic upgrade head` before the API starts (#122). Whether the first Alembic deploy (#231, Dec 1) ran it on Render is not confirmed yet: its deploy log should show `Running upgrade  -> 20c674679624, baseline (#122)`.
- The production LLM is still OpenAI `gpt-4o-mini` (checked Dec 1, #187), although OpenAI is out of the tested scope; moving production to Claude is a listed follow-up. A user who connects their own AI key runs their agent on that key (#191).
- `.github/workflows/keep-alive.yml` pings `/health` every 10 minutes, 13:00–21:59 UTC on weekdays, through the repository variable `PRODUCTION_API_BASE_URL`. GitHub runs scheduled workflows on a best-effort basis, so runs can be late or missing.
- CD only pushes images to GHCR; Render builds and deploys from `main` on its own.

---
## 5. Agent Decision Sequence

```mermaid
sequenceDiagram
    autonumber

    participant Scheduler
    participant Agent as Agent Layer
    participant LLM
    participant Policy
    participant Operator
    participant Broker as Paper Broker

    Scheduler->>Broker: Refresh unfinished orders (fills) for every enabled agent, even when the tick then skips
    Scheduler->>Agent: Start tick (skipped if the market is closed or the kill switch is on)
    Agent->>Agent: Take the agent's cycle lock (skip the tick if another cycle or sweep holds it)
    Agent->>Agent: Gate: expire stale approvals, close out orphaned cycles (EXECUTING only after 600 s)
    Note over Agent: Skip the tick if a cycle is still waiting for approval or being reconciled
    Agent->>Broker: Read account, positions, open orders and clock (once per tick)

    loop Each symbol in the agent's watchlist
        Agent->>LLM: Send market and account context for the symbol
        LLM-->>Agent: Return BUY, SELL or HOLD proposal

        alt HOLD, or OBSERVE_ONLY mode
            Agent->>Agent: Record the decision (nothing is submitted)
        else AUTO mode
            Agent->>Policy: Evaluate all policies
            Policy-->>Agent: ALLOW or DENY
            opt ALLOW
                Agent->>Broker: Submit paper order (the gateway verifies the policy token)
                Broker-->>Agent: Return order result
            end
        else REQUIRED mode (default)
            Agent->>Policy: Preview policies (non-binding)
            Agent->>Agent: Park the cycle in PENDING_APPROVAL (expires after 24 h), go on to the next symbol
        end
    end

    Agent-->>Scheduler: Publish tick result
    Note over Scheduler,Agent: Later ticks skip this agent while an approval is pending

    Operator->>Agent: Approve or reject in a separate API call (409 agent busy while a cycle or sweep holds the lock)
    opt Approved
        Agent->>Policy: Binding re-check on fresh account state
        Policy-->>Agent: ALLOW or DENY
        opt ALLOW
            Agent->>Broker: Submit paper order (the gateway verifies the policy token)
            Broker-->>Agent: Return order result
        end
    end
```

### Sequence Summary

1. The Scheduler starts a tick. It first refreshes open orders' fills from Alpaca (#215). Then the tick is skipped if the kill switch is on or the market is closed.
2. The Agent takes the agent's cycle lock, so a manual cycle and a scheduled sweep for the same agent never run at once (the tick is skipped if another cycle or sweep holds it). The gate then expires stale approvals and closes out cycles a restart left behind (#185); an `EXECUTING` one only after 600 s (#211). The tick is also skipped if a cycle is still waiting for approval or being reconciled. It then reads the paper account (cash, positions, open orders and market status) once for the whole tick.
3. For each symbol in the agent's watchlist, the Agent sends structured market and account context to the LLM. If the account could not be read, the context says so and the prompt requires a HOLD.
4. The LLM returns a `BUY`, `SELL`, or `HOLD` proposal for that symbol.
5. A HOLD, or any proposal in OBSERVE_ONLY mode, is recorded and nothing is submitted.
6. In AUTO mode the Policy layer evaluates the proposal, and only an allowed proposal is submitted to the Paper Broker. The gateway first verifies the order's policy token (#123).
7. In REQUIRED mode (the default) the proposal is parked in `PENDING_APPROVAL` with a non-binding policy preview, and the sweep goes on to the next symbol; it doesn't wait for the operator. Later ticks skip the agent until the approval is approved, rejected or expired (24 h). The approval is a separate API call (`POST /agent/approvals/{id}/approve`) that takes the agent's cycle lock, so it gets 409 "agent busy" while a cycle or sweep holds it. If an operator approves it, the policies are re-checked against fresh account state before anything is submitted.
8. A denied or rejected proposal is recorded without contacting the broker, and the Agent publishes the tick result.

**Recorded examples (Dec 1, 2026):** [an AUTO sweep that trades](../wiki/Business-Day-Run-Results#watch-the-day) · [a REQUIRED approval](../wiki/Business-Day-Run-Results#human-approval-required-mode) · [a policy denial](../wiki/Business-Day-Run-Results#a-guardrail-denial).
