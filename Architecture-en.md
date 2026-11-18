# Architecture

[🇷🇺 Русский](Architecture) | 🇬🇧 English

> Full folder guide — `docs/project-structure.md`; DB model — [Data-Model-en](Data-Model-en).

## High-level flow

```
./run.sh
  ├─ migrations (SQLite, no Docker — ADR-002)
  ├─ pnpm sync      Metrika Reporting API → raw_responses → channel_stats/…  (ETL)
  ├─ Fastify API    :4000  /api/*  (Swagger at /docs)
  └─ React UI       :5173  Vite, TanStack Query
                                │
                 ReportSnapshotBuilder (immutable snapshot)
                                │
                    ┌───────────┴───────────┐
                 DOCX (docx)            PDF (puppeteer)
              docx/determinize        pdf/determinize
              — one snapshotId → byte-identical files
```

## Monorepo (pnpm workspaces)

| Path | Package | Contents |
|---|---|---|
| `code/frontend` | `@pca/frontend` | React 18 + Vite, pages `src/routes/*`, features `src/pages/app/*`, charts `src/components/charts/*` (ECharts wrapper with light/dark themes), i18n `src/i18n/dict.ts` (RU/EN, 1000+ keys) |
| `code/backend` | `@pca/backend` | Fastify 5, `src/routes/*` (auth, report, hypotheses, decisions, b2b, settings, live, admin…), `src/report/*` (snapshot-builder, docx/, pdf/, chart-renderer, ai-insights), `src/metrika/*` (Reporting API client), `src/db/` (better-sqlite3, migrations + repository pattern), `src/live/` (pc-goals funnel), `src/auth/` (scrypt, sessions) |
| `code/shared` | `@pca/shared` | Types (`ReportSnapshot`, `Hypothesis`, `ICE_CONFIG`), report sections (single source for DOCX/PDF/UI), hypothesis validation, aggregation utils |

## Backend: key routes (summary)

| Route | Purpose |
|---|---|
| `POST /api/auth/login` · `POST /api/auth/logout` · `GET /api/auth/me` | Sessions (cookie `pca_session`, HttpOnly), scrypt passwords |
| `GET /api/overview` | Hero status, KPI tiles, digest, weak spots, UTM |
| `GET /api/channels` · `/api/traffic` · `/api/behavior` · `/api/funnel` | Channel cuts, Sankey/UTM, behavior, funnel |
| `GET /api/kpi` · `/api/goals` | KPI plan → fact, Metrika goals, what-if |
| `GET /api/live` · `/api/live/funnel` | Live counters and pc-goals participant funnel |
| `POST /api/report/build` · `GET /api/report/download/:id/:format` · `GET /api/report/snapshots` | Immutable snapshot build, DOCX/PDF export (?lang=ru|en), history |
| `POST /api/report/insights` | AI analysis of a snapshot (provider chain) |
| `GET/POST/PATCH/DELETE /api/hypotheses` · `/api/decisions` | Hypotheses (problem/solution) and Decision Log |
| `GET/POST/PATCH/DELETE /api/b2b` | B2B deals (manual input, kanban + table) |
| `GET/PUT /api/settings` · admin: `/api/admin/*` | Settings, users, AI providers, audit log |

## Report: deterministic rendering

1. `POST /api/report/build` builds a `ReportSnapshot` (the whole period context in one JSON: KPI, channels, funnel, behavior, B2B, marketing weeks, geo/device, pages) and stores it in `report_snapshots` (`generated_at`, `payload`). The snapshot is **immutable**.
2. Rendering: `buildDocx(snapshot, locale)` / `buildPdf(snapshot, locale)`. Charts render **once** from the snapshot (`renderReportCharts`) and are embedded identically into both formats.
3. Determinism: `docx/determinize.ts` and `pdf/determinize.ts` pin dates to the snapshot's `generatedAt` (DOCX core-properties; PDF `/CreationDate`/`/ModDate`). Tests assert byte-identity of two exports of one snapshot.
4. i18n: `?lang=en` — EN chrome and EN sections; the file gets an `-en` suffix.

## AI analysis

`ai-insights.ts`: the prompt is assembled from the snapshot (no invented numbers — snapshot figures only), the answer is structured per the report's sections. The provider chain is configured in the admin panel (`ai_providers`); a failing provider is excluded and the next one takes over. Attribution (`aiGeneratedBy`) is shown in the UI. Usage is logged to `ai_usage`.

## Frontend: page structure

`routes/<page>.tsx` = composition of widgets from `pages/app/*`; data — TanStack Query keyed by period/segment; charts — `EChart` (lazy-loads echarts ~1.1MB), themes via `applyLabelStyle` (light/dark); i18n — `useT()`; the B2C/B2B segment changes tile composition (in B2B the 300-goal tiles are hidden with an explanation).

## Architecture decisions (ADR)

`docs/decisions/` — numbered ADRs: 002 (SQLite without Docker), 005 (ICE as a product), 006 (100% coverage), etc. New dependencies outside the fixed stack require an ADR.
