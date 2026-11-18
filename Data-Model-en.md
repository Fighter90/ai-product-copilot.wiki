# Data Model

[🇷🇺 Русский](Data-Model) | 🇬🇧 English

> Source: `docs/data-model.md`. DB: SQLite (`better-sqlite3`), no Docker (ADR-002). Migrations: `code/backend/src/db/migrations`, journal `_migrations`.

## Two layers: raw and derived

**Core principle**: every Metrika response is stored in `raw_responses` BEFORE normalization. The dashboard and reports read only the DB (never the live API), and every number traces back to the original response.

## Main tables

### Raw (traceability)

| Table | Stores | Keys |
|---|---|---|
| `raw_responses` | Full Metrika JSON responses per report/chunk | `query_hash`, `date_from`, `date_to` — day-by-day history; repeated sync appends |
| `sync_runs` | ETL runs: period, status, counters | |

### Derived (marts)

| Table | Grain | Example fields |
|---|---|---|
| `channel_stats` | day × channel | visits, applications, paid markers, CR; WoW computed client-side |
| `utm_stats` | day × utm_source/medium/campaign | visits, applications; UTM coverage |
| `geo_device_stats` | day × country/device | visits, CR |
| `page_stats` · `exit_page_stats` | page | visits, bounce, depth; entry/exit |
| `goals` | Metrika goal | type, funnel role, status (live/sleeping/archived) |
| `b2c_payments` | B2C payments (import/manual) | date, amount |
| `b2b_manual` | B2B deals (manual CRUD) | company, tickets, stage (lead→negotiation→…→paid), date, amount |

### Methodology

| Table | Stores |
|---|---|
| `hypotheses` | Hypotheses: `kind` (problem/solution), format statement (audience/action/condition), ≥3 assumptions, ≥2 methods, ICE (I, C, E — product), traffic-light criteria, deadline, kanban stage |
| `decisions` | Decision Log: hypothesis ref, date, decision, method, cut, evidence (quote+source), outcome (green/yellow/red) + rationale, next step, decided-by |
| `report_snapshots` | Immutable report snapshots: `id` (uuid), `generated_at`, period, `payload` (full context JSON), kpi_target/kpi_paid (pinned plan→fact) |
| `ai_providers` | LLM chain: name, base URL, model, key (encrypted with app secret), exclusion flag |
| `ai_usage` | LLM call log: provider, model, tokens, status |
| `notifications` | In-app notifications |
| `audit_log` | Action journal (admin): who, what, when |
| `app_settings` | KV settings (KPI target, pinned goal, etc.) |
| `users` · `sessions` | Users (scrypt), sessions (cookie tokens) |
| `marketing_weekly` | Weekly marketing grid (visits/link-clicks/payments per partner) |
| `protected_days` · `datalens_events` | Service tables |

## Consistency rules

- **Application ≠ paid ticket**: `goalReaches` (reg_step1) are applications; payments = B2C import + B2B `stage='paid'`. Never mixed.
- **Visits**: single source `periodTotals(stats)` — the Overview card, funnel and KPI always agree (±0%).
- **Day-by-day history**: `raw_responses(query_hash, date_from, date_to)` and daily marts allow repeated sync without overwriting — WoW comparisons and reproducibility.
- **Snapshot is immutable**: a rebuild creates a new `id`; report history keeps all snapshots with a «Current» badge.
- **B2B is manual input**: Metrika cannot see the B2B pipeline; everything goes through `b2b_manual` with CRUD and validation (tickets ≥ 1).
