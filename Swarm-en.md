# Agent Swarm

[🇷🇺 Русский](Swarm) | 🇬🇧 English

> Source: `scripts/swarm/README.md`. Run: `node scripts/swarm/orchestrator.mjs --max 1` (from the repo root). Tasks come from Linear (workspace `analitics-platform`, team **ANA**, state **Todo** + label **`swarm`**).

## The idea

A deterministic finite-state machine (Node, **no LLM**) drives a task through the full development loop: claim → develop → test → review → document → release (PR → CI → merge → version → CHANGELOG → tag → GitHub Release → deploy). The orchestrator **never decides what code to write** — it manages git/pnpm/gh and feeds context to the LLM roles via `opencode run --auto`.

## Roles

| Role | Runs on | Does |
|---|---|---|
| **Orchestrator** | Node, no LLM | FSM: pick, branch `swarm/ana-xxx`, workers, marker parsing (`SWARM_PICK::`, `VERDICT:`, `DEV_SUMMARY:`), git/gh/pnpm |
| **Clerk** | LLM | The only role touching Linear: claim → In Progress, Done/Canceled + evidence |
| **Executor** | LLM | Implements the issue red-first on the branch; commits; prints `DEV_SUMMARY: status: …` |
| **Tester** | **no LLM** | `pnpm test:ci` gates (lint+format+typecheck+coverage 100%+build+node --test); a red run returns the output tail to the executor |
| **Reviewer** | LLM, **fresh context** | Sees ONLY the diff and the issue (never the executor's reasoning). Verdict `VERDICT: ACCEPT/RETURN` (≤3 rounds) |
| **Documenter** | LLM | changelog bullets (RU) + «Intentionally not changed» + `STORY:` |
| **Release manager** | no LLM | PR → checks → squash-merge → patch bump → sync-versions → CHANGELOG → main CI → tag → Release → deploy → health gate |

## The loop

```
Linear(Todo+swarm) → clerk: claim → In Progress
  → executor: red-first code on the branch
  → tester: pnpm test:ci (no LLM)
  → reviewer: ACCEPT → continue; RETURN → back to executor (≤3 rounds)
  → documenter: changelog + STORY
  → release manager: PR → merge → v3.4.x → CHANGELOG → tag → Release → deploy → health
  → clerk: Linear Done + evidence; branch deleted
```

## Isolation and safety rails

- All operations happen in a dedicated worktree `.swarm-worktree/` (the user's tree and its `data/` are untouched; gates in a clean worktree are deterministic).
- Only Todo+`swarm` tasks are claimed; `--max N` (tasks per run), `--dry-run`, `--no-release` (stop after ACCEPT), `--rounds N`.
- `.task-board/lock` blocks a second instance; any error → the clerk comments «⚠️ Swarm failed at <step>», the issue stays In Progress, the branch is preserved.

## Known pitfalls (do not rediscover)

- `git push` without upstream silently fails — push explicitly.
- Never start the swarm off `main`; `checkout -B` recreates task branches; reflog recovers lost commits.
- The clerk may echo a template with `<…>` placeholders — the parser rejects them (regression test `orchestrator.test.mjs`).
- The reviewer must stay «fresh» — never receive the executor's reasoning.
- Foreign orchestrators (other projects on the same Linear workspace) may claim ANA tasks — the babysitter sweeps stale claims when our orchestrator is not running.

## Regression

Final runs — 6 parallel agents by zone (guest/landing, roles/admin, overview/KPI, funnel/goals, reports/cross-check, CRUD/B2B) × RU/EN × mobile + operator verification of every FAIL candidate on the live prod.
