# Deployment & Ops

[🇷🇺 Русский](Deployment) | 🇬🇧 English

> Sources: `deploy/deploy.sh`, `deploy/DEPLOY.md`, `docs/ops-runbook.md`. Prod: VPS (Timeweb), `/opt/pca`, systemd unit `pca-api`.

## Prod topology

| Component | Where | How |
|---|---|---|
| API | `/opt/pca`, systemd `pca-api` | Node 22, `code/backend/dist`, port 4000 behind nginx |
| Frontend | `/opt/pca/frontend/dist` | static, nginx + SPA-fallback |
| SQLite | `/opt/pca/data/productcamp.sqlite` | WAL mode; `data/` not in git |
| `.env` | `/opt/pca/.env` | all secrets (Metrika token, LLM keys, demo passwords) — **server only** |
| Health | `GET /api/health` | `{"status":"ok","version":"…","build":"…"}` — the deploy gate |
| Backups | `/opt/pca/backups` | `deploy/backup.sh` (systemd timer), keeps 14 copies; `scripts/pull-backup.sh` pulls locally |

## Manual deploy (deploy.sh)

```bash
SSH_KEY=~/.ssh/pca_deploy ./deploy/deploy.sh
# inside: build → rsync dist (backend+frontend) to the server → restart pca-api
#   → gate: curl /api/health must return the build version, otherwise FAIL
```

Variables: `SSH_HOST` (default `root@YOUR_SERVER_IP`), `SSH_PORT`, `SSH_PASS` (keys preferred).

## CI/CD

`.github/workflows/`: `ci` (lint/format/typecheck/coverage/build), `e2e`, `security`, `pr-lint`, `review` (AI code-review on PRs), `release.yml` (on tag `v*.*.*`: verify → package → GitHub Release → deploy job). ⚠️ While Actions is billing-blocked — deploys run manually via `deploy.sh`, and `deploy-completer` finishes release commits.

## Releases

SemVer + `CHANGELOG.md` + conventional commits. A release = patch bump in `package.json` → `pnpm sync-versions` (updates versions in docs/READMEs) → CHANGELOG entry → tag `vX.Y.Z`. Recent releases — [Releases-en](Releases-en).

## Ops routine

| Task | How |
|---|---|
| Service status | `systemctl status pca-api`; `curl -s https://dashboardcamp.ru/api/health` |
| Logs | `journalctl -u pca-api -f` |
| Fresh backup | `ls -lt /opt/pca/backups | head`; locally: `./scripts/pull-backup.sh` |
| DB restore | stop `pca-api` → replace `productcamp.sqlite` (+`-wal`, `-shm`) → start |
| Refresh DataLens token | `scripts/refresh-datalens-token.mjs` (via `yc iam create-token`, secrets from env only) |
| Rotate demo passwords | see [Security-en](Security-en) |

## Local development

```bash
pnpm i && cp .env.example .env   # fill METRIKA_OAUTH_TOKEN / COUNTER_ID
./run.sh                          # migrations → sync → API :4000 → UI :5173
pnpm --filter @pca/backend dev    # API only
pnpm test:ci                      # all gates (see Testing)
```
