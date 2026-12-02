# Data Model

*Written December 1, 2026 from `backend/app/db/models.py`, `backend/app/db/enums.py` and the Alembic baseline on `main` @ `8ab332e`.*

The app keeps its own state in one PostgreSQL 16 database (Supabase in production; see [Data Sources](../wiki/data-sources)). Prices, balances, positions and fills stay at Alpaca and are read at run time. The database holds the users, their encrypted keys, the agent's configuration, every decision cycle and the audit trail. The models are async SQLAlchemy 2 classes.

## Tables

| Table | What it holds | Key columns |
|---|---|---|
| `users` | People who sign in | `email` (unique), `password_hash`, `role` (VIEWER by default, OPERATOR, ADMIN, AUDITOR), `is_active`, `scheduler_enabled` (the user's own scheduler switch) |
| `password_reset_tokens` | Single-use, 30-minute password reset tokens (#166) | `user_id`, `token_hash` (SHA-256 only, never the token), `expires_at`, `used_at` |
| `trading_accounts` | A user's Alpaca paper account | `user_id`, `provider` (ALPACA), `encrypted_api_key`, `encrypted_api_secret` (Fernet), `is_paper` (CHECK `is_paper = true`), `is_connected`; unique (`user_id`, `provider`) |
| `llm_credentials` | A user's own OpenAI or Claude key (#191) | `user_id` (unique: one per user), `provider`, `encrypted_api_key` (Fernet), `is_connected` |
| `account_snapshots` | Balances saved each time a user with a connected account reads `GET /api/v1/broker/account` | `account_id`, `observed_at`, `cash`, `equity`, `buying_power`, `last_equity`, `daily_pnl`, `daily_pnl_percent` |
| `policy_sets` | The policy version an agent points to | `version` (unique; auto-created as `P-DEFAULT`), `limits_json`, `is_active` |
| `agent_configs` | One trading agent | `account_id`, `policy_set_id`, `name`, `watchlist` (JSON), `strategy_version` (S-001…S-007 or DYNAMIC), `approval_mode` (OBSERVE_ONLY, REQUIRED, AUTO), `enabled`, `max_symbol_allocation` (CHECK ≤ 0.10), `target_allocation`, `cash_reserve`, `daily_loss_limit`, `cadence_minutes` (CHECK = 15), `llm_timeout_seconds` and `llm_keep_alive_minutes` (#203; NULL = server default) |
| `agent_cycles` | One decision cycle; a scheduled sweep makes one per watchlist symbol | `agent_id`, `trigger` (SCHEDULED, MANUAL), `status`, `status_changed_at` (#211), `failure_code`, `failure_message`, `snapshot_json` (the context sent to the model), `prompt_version`, `prompt_revision`, `prompt_text`, `llm_raw_response`, `proposal_json`, `policy_decision` (ALLOW, DENY or NOT_EVALUATED, #121), `policy_result_json`, `correlation_id` |
| `cycle_approvals` | The human decision on a REQUIRED-mode proposal | `cycle_id` (unique), `status` (PENDING, APPROVED, REJECTED, EXPIRED, NOT_REQUIRED), `proposal_hash` (SHA-256), `expires_at`, `actor_id`, `acted_at`, `comment`, `policy_result_json` (the non-binding preview) |
| `broker_orders` | Every order the agent sent to Alpaca, saved before the POST | `decision_id` (→ `agent_cycles.id`), `client_order_id` (unique; the cycle id, for dedup), `broker_order_id`, `status` (PENDING_SUBMISSION, SUBMITTED, ACCEPTED, PARTIALLY_FILLED, FILLED, CANCELED, REJECTED, RECONCILING), `symbol`, `side`, `requested_quantity`, `filled_quantity`, `average_fill_price` |
| `agent_schedules` | A user's schedule for an agent | `user_id`, `agent_id`, `interval_minutes`, `enabled`; unique (`user_id`, `agent_id`) |
| `system_runtime_controls` | The global kill switch (row key `global`) | `key`, `kill_switch_enabled`, `updated_by` |
| `kill_switch_events` | Every kill-switch change request, append-only (#72) | `occurred_at`, `actor_id`, `previous_enabled`, `new_enabled`, `outcome`, `reason`, `scope` (GLOBAL, or USER for a user's own scheduler), `target_user_id` |
| `audit_events` | The general append-only audit trail (#141) | `occurred_at`, `actor_type`, `actor_id`, `event_type` (for example `AGENT_CONFIG_UPDATED`, `AGENT_STRATEGY_UPDATED`, `AGENT_SCHEDULE_UPDATED`, `LLM_KEY_CONNECTED`, `MANUAL_ORDER_SUBMITTED`), `entity_type`, `entity_id`, `details` (JSON) |

Cycle statuses (`agent_cycles.status`): PENDING, COLLECTING, REASONING, VALIDATING, PENDING_APPROVAL, EXECUTING, COMPLETED, HOLD, REJECTED, FAILED, SKIPPED, RECONCILING, CANCELLED.

Notes:
- No table stores a plaintext key or the signed `policy_token` (#175).
- Orders from the manual order ticket (`POST /api/v1/broker/orders`) are not in `broker_orders`; each attempt is an `audit_events` row (`MANUAL_ORDER_SUBMITTED`, `_BLOCKED` or `_FAILED`, #162).
- `agent_configs.model_provider` and `model_name` are unused. The provider, model and key source (USER or SERVER) of each cycle are in `agent_cycles.snapshot_json`, under `observability`.

## Main relations

```mermaid
erDiagram
    users ||--o{ trading_accounts : owns
    users ||--o| llm_credentials : "own AI key"
    users ||--o{ agent_schedules : schedules
    trading_accounts ||--o{ agent_configs : "trades for"
    trading_accounts ||--o{ account_snapshots : balances
    policy_sets ||--o{ agent_configs : "policy version"
    agent_configs ||--o{ agent_schedules : "scheduled by"
    agent_configs ||--o{ agent_cycles : runs
    agent_cycles ||--o| cycle_approvals : "REQUIRED mode"
    agent_cycles ||--o{ broker_orders : "decision_id"
    users ||--o{ audit_events : actor
    users ||--o{ kill_switch_events : actor
```

## Schema changes

Alembic since December 1, 2026 (#231, closing #122): `backend/entrypoint.sh` runs `alembic upgrade head` at every container start, before the API or the Celery worker starts (outside Docker, run it yourself from `backend/`). The only migration so far is the baseline `backend/migrations/versions/20c674679624_baseline.py`; CI runs `alembic upgrade head` and `alembic check` before the tests.
