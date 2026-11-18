# Testing & Gates

[🇷🇺 Русский](Testing) | 🇬🇧 English

> Source: `docs/testing-strategy.md`, ADR-006. The goal is **100% coverage** (entry/bootstrap files excluded; the 100% threshold applies to everything else in CI).

## The pyramid

| Level | Tool | Covers | Examples |
|---|---|---|---|
| Unit | vitest | pure functions, math, validation | `lib/funnel.test.ts` (ECharts label boundary calibration), `shared/format-goal` |
| Functional/Integration | vitest + real SQLite | repositories, API via `app.inject` (Fastify), migrations | `routes/report.test.ts`, `db/repositories/*.test.ts` |
| Component | vitest + Testing Library | React pages: render, form validation, API mocks | `routes/funnel.test.tsx`, `pages/app/Decisions.test.tsx` |
| E2E | Playwright | critical scenarios on the live stack | `.github/workflows/e2e.yml` |
| Acceptance | §14 checklists | iteration acceptance criteria | `docs/` |

## Gates (`pnpm test:ci`)

```
lint (eslint --max-warnings=0)
→ format:check (prettier)
→ typecheck (tsc --noEmit, strict)
→ coverage: unit+functional+component (100% across stmts/branch/funcs/lines)
→ build (backend + frontend + shared)
→ node --test scripts/swarm/ (swarm FSM parsers)
```

All gates must be green before merge; CI repeats them on PRs and main.

## Culture

- **Red-first**: the swarm executor writes a failing test before the code (the Tester's return contains the output tail).
- **Every iteration ships tests**: a feature without tests is not done.
- **Prod regression**: after releases — 6 zones × RU/EN × mobile (fail screenshots in `/tmp/ui-test-screens/`), every FAIL candidate is operator-verified before it enters Linear.
- **Patterns**: boundary tests calibrate estimates (e.g., the funnel trapezoid estimate), «determinism» (sha256 of two exports), «empty rows never reach the API», «application ≠ payment».

## Useful commands

```bash
pnpm test:ci                        # all gates at once
pnpm --filter @pca/frontend exec vitest run src/routes/funnel.test.tsx
pnpm coverage                       # full run with coverage
pnpm --filter @pca/backend exec vitest -u   # update snapshots (deliberately!)
```
