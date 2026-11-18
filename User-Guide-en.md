# User Guide

[🇷🇺 Русский](User-Guide) | 🇬🇧 English

> Live: [dashboardcamp.ru](https://dashboardcamp.ru). Roles: **admin** (everything + admin panel) and **analyst** (monitoring + analytics + work).

## Sign in

`/login` → email + password (autocomplete, format validation). Session — HttpOnly cookie. Language: **RU/EN** toggle in the top bar; theme: moon/sun button; mobile: burger menu.

## Monitoring

| Page | Shows |
|---|---|
| **Overview** | Hero «On track to 300?» with SMART line and forecast, tiles GOAL/APPLICATIONS/PAID/REMAINING (hidden in the B2B segment with an explanation), 4 charts with 🟢🔴💡 captions, weak spots with numbers and «→ hypothesis», weekly digest, UTM table |
| **Live** | Live: visits/visitors/pageviews/bounce/avg. time, 60s auto-refresh |
| **Metrika Goals** | Goals table: type, JS event, funnel role, reaches, Δ vs previous period |
| **pc-goals Funnel** | Participant funnel: Visits → registration → cart → order → payment |

## Analytics

| Page | Shows |
|---|---|
| **Traffic** | Channels, Sankey «source → search system → campaign», UTM table with named campaigns and coverage |
| **Behavior** | Bounce/depth/time per page, problem pages, entry/exit, click-to-sort |
| **Funnel & B2B** | Conversion funnel (ECharts + text mirror), stage losses, B2B block |
| **KPI & Forecast** | Plan → fact (cumulative), goal date forecast, «+N days (behind)», what-if slider «Traffic ±N%», disclaimer «forecast by applications, not payments» |
| **Data** | DataGrid marts + DataLens (CSV datasets) |

## Work

| Page | Does |
|---|---|
| **Report** | Immutable snapshot build for a period → 17–18 section preview → DOCX/PDF export (RU/EN, byte-deterministic) → AI analysis of the snapshot |
| **Hypotheses** | 6-column kanban (Draft/In check/Confirmed/Partial/Rejected/Overdue); a new hypothesis is either a **Problem** (audience + pain + evidence) or a **Solution** (hypothesis + criterion); requires ≥3 assumptions, ≥2 verification methods, ICE (product), traffic light, deadline; «View» popup, weak-spot «→ hypothesis» prefills |
| **Decisions** | Decision Log: hypothesis ref, decision «what we do», cut, evidence (quote/number + source), outcome 🟢🟡🔴 + rationale, next step, decided-by. Findings are optional rows |
| **History** | All snapshots: period, author, plan→fact, «Current» badge, open any snapshot's full report |
| **B2B Deals** | Stage kanban (drag&drop) + table; inline validation (tickets ≥ 1); amount and tickets feed the KPI |
| **Marketing** | Weekly partner grid: landing visits, link clicks (email/tg), goals, payments, B2B applications — the source of the report's «Marketing» section |
| **DataLens** | Typed CSV datasets and team dashboard links |
| **Help** | 24 articles with search + a help-grounded RAG assistant |

## Admin panel (admin only)

| Section | Features |
|---|---|
| Users | Create (one-time password shown once), role change, deactivation, password reset |
| AI providers | Chain: order, activity, keys (masked), connection test, 30-day usage |
| Metrika | Goal and deadline (SMART), «Reset goal», token test |
| Integrations | DataLens etc. |
| Audit log | who/what/when |

## Typical scenarios

1. **Morning check** — Overview (hero+digest) → Live → weak spots.
2. **Weekly report** — Report → 7d → Build → Export DOCX/PDF → attach.
3. **Prioritization** — weak spots → «→ hypothesis» → Hypotheses kanban (ICE sorts).
4. **Week wrap-up** — Decisions: record the outcome of every verified hypothesis.
5. **B2B deal** — B2B Deals → new (company, tickets, amount) → drag through stages.
