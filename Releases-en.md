# Releases

[🇷🇺 Русский](Releases) | 🇬🇧 English

> SemVer + `CHANGELOG.md` + conventional commits. Full history — `CHANGELOG.md` in the repo; milestones below.

## Release format

Patch bump of `package.json` → `pnpm sync-versions` (syncs versions in docs/READMEs) → CHANGELOG entry → commit → tag `vX.Y.Z` → `release.yml` (verify → package → GitHub Release → deploy). One release = one swarm task.

## Milestones (v3.4.x, November 2026)

| Version | Contents |
|---|---|
| v3.4.29 | Starting point of the final sprint: dashboard, reports, kanban, admin |
| v3.4.47–48 | Regression #1 (137 checks): 114/121 → a wave of fixes; DOCX determinism (ANA-188) |
| v3.4.52–56 | Goal/SMART/deadline on KPI (ANA-166), forecast with disclaimer (ANA-184), B2B segment hides goal tiles (ANA-176), donut without a duplicated title (ANA-185) |
| v3.4.58 | «Marketing» section in the report (ANA-165): partner weeks → DOCX/PDF |
| v3.4.59–61 | Funnel: stage labels (ANA-177 r1/r2), behavior: sorting + single-line «/» (ANA-178/179), PDF determinism (ANA-195) |
| v3.4.62–63 | Decisions: findings optional + width fixes (ANA-198); machinery: full diff to the reviewer (ANA-196) |
| **v3.4.64** | **ANA-177 round 3** — value-only funnel labels (no mid-word breaks); **ANA-199** — pending state for Export DOCX/PDF |

## Practice

- One release = one swarm task (`scripts/swarm/`); the release manager does the squash-merge, patch bump, CHANGELOG, tag and deploy with the health gate.
- «Intentionally not changed» is a mandatory section of the reviewer/documenter record (what must not be touched).
- Release history is visible in GitHub Releases (tags `v*.*.*`).

## Current state

- Prod: v3.4.64 (health: `{"status":"ok","version":"3.4.64","build":"…"}`).
- 50 ANA issues closed; the swarm queue is empty; final regression #3 — 92 tests (89 PASS, defects fixed and verified).
