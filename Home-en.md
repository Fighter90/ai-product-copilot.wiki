# ProductCamp Analytics Copilot

> A local analytics tool for the ProductCamp «Conversions & Leadgen» track team: pulls Yandex.Metrika data, builds an interactive conversion dashboard, and generates a report with verifiable hypotheses for growing paid-ticket sales.

[🇷🇺 Русский](Home) | 🇬🇧 English

---

## In one paragraph

`./run.sh` — and everything works: the parser pulls the full set of Metrika aggregates into local SQLite, the dashboard shows the **visits → applications → paid** funnel with channel and UTM breakdowns, and the report (DOCX/PDF) is rendered from an immutable snapshot — one `snapshotId` yields a byte-identical file. Hypotheses follow a strict format (assumptions, verification methods, ICE prioritization), decisions are recorded in the Decision Log.

## Key facts

| | |
|---|---|
| Stage | MVP, live at [dashboardcamp.ru](https://dashboardcamp.ru) |
| Current version | v3.4.64 (see [Releases-en](Releases-en)) |
| Stack | React 18 + Vite + TailwindCSS + shadcn/ui + Apache ECharts + TanStack Table · Node.js 22 + Fastify 5 + TypeScript strict · SQLite (better-sqlite3) |
| Data | Yandex.Metrika Reporting API (OAuth), counter set in `.env` (`COUNTER_ID`) |
| LLM | Provider chain: OpenRouter → YandexGPT → GigaChat (Anthropic as fallback), admin-managed |
| Access | Team-private repository |

## Quick start

```bash
git clone https://github.com/Fighter90/ai-product-copilot.git
cd ai-product-copilot
cp .env.example .env          # fill in METRIKA_OAUTH_TOKEN, COUNTER_ID, etc.
./run.sh                      # migrations → sync → API :4000 → UI :5173
```

Details and environment variables — [Deployment-en](Deployment-en).

## Reading this wiki

| I want to… | Section |
|---|---|
| Understand the code and data flow | [Architecture-en](Architecture-en) |
| Learn what lives in SQLite and why | [Data-Model-en](Data-Model-en) |
| Use the dashboard (roles, pages) | [User-Guide-en](User-Guide-en) |
| Write hypotheses and decisions properly | [Methodology-en](Methodology-en) |
| Understand the «no number outside raw_responses» rule | [Anti-Hallucination-en](Anti-Hallucination-en) |
| Deploy / operate the server | [Deployment-en](Deployment-en) |
| Work with the Metrika API | [Metrika-API-en](Metrika-API-en) |
| Run the agent swarm on a task | [Swarm-en](Swarm-en) |
| Write tests and pass the gates | [Testing-en](Testing-en) |
| See what changed between versions | [Releases-en](Releases-en) |
| Learn where passwords and secrets live | [Security-en](Security-en) |

## Product principles (short)

1. **Anti-hallucination above all** — not a single number in the report that can't be traced to `raw_responses` in SQLite.
2. **Single source of truth for reports** — PDF and DOCX render from one immutable `ReportSnapshot`; byte-identity is covered by tests.
3. **A hypothesis without the format is not a hypothesis.** The UI blocks saving without ≥3 assumptions, ≥2 verification methods, traffic-light criteria and a deadline.
4. **ICE = I × C × E** (product, not the mean) — see ADR `docs/decisions/005-ice-product-vs-mean.md`.
5. **Application ≠ paid ticket** — explicit separation in code and UI everywhere.
6. **B2B is manual input** (`b2b_manual` with CRUD) — Metrika does not cover the B2B pipeline.
7. **The Decision Log closes the loop** — a decision without a record in `decisions` is not considered made.

## Background

Built by track volunteers in under 3 weeks before the camp (deadline 2026-11-21): the gap between «>300 applications» in Metrika and actual paid tickets, manual Excel exports, hypotheses buried in chats. The tool replaces that process with one reproducible pipeline. Development was done by a swarm of AI agents — see [Swarm-en](Swarm-en).
