# Anti-Hallucination

[🇷🇺 Русский](Anti-Hallucination) | 🇬🇧 English

> Source: `docs/anti-hallucination.md`. The product's core value — **every number traces back to the original Metrika response**.

## Rules (mandatory in code and review)

| # | Rule | How it's enforced |
|---|---|---|
| 1 | Every number → `raw_responses` | ETL stores the raw JSON BEFORE normalization; marts are derived; UI/report read only the DB |
| 2 | The report renders only from a snapshot | `ReportSnapshot` immutable; DOCX/PDF make no Metrika calls and use no `Date.now()`/LLM in the render path |
| 3 | Determinism | one `snapshotId` → byte-identical files; dates pinned from `generatedAt` (DOCX core-properties, PDF Info); tests assert sha256 |
| 4 | Application ≠ payment | `reg_step1`/`goalReaches` are applications; payments = B2C import + B2B `paid`; never summed together |
| 5 | B2B is manual input | Metrika can't see B2B; only `b2b_manual` (CRUD + validation) |
| 6 | Forecasts carry a disclaimer | «forecast by applications, not payments» on KPI/funnel |
| 7 | AI analysis invents nothing | the prompt receives snapshot figures only; the answer is structured per sections; provider attribution is recorded |

## What this means in practice

- **Dashboard ≠ Metrika.** The dashboard = marts computed from raw responses by uniform rules (`periodTotals` — the single source of visits for cards and the funnel).
- **Reconciliation is always possible**: via `query_hash` any mart row leads back to the raw response for manual recomputation.
- **The snapshot freezes context**: a report for a period won't «drift» when a sync adds data — a new period means a new snapshot, the old one stays as it was.
- **No LLM in the render path**: AI analysis is a separate step over a finished snapshot; its text never reaches DOCX/PDF without an explicit user action.

## Review checklist (before merge)

1. A new number in UI/report — which mart field? Which raw report fills it?
2. Any `new Date()`/`Date.now()` in the report render path?
3. Are applications and payments ever mixed?
4. For a new export format — is there a byte-identity test?
5. AI prompt — snapshot context only, no free-floating «data»?
