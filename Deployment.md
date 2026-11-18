# Деплой и ops

🇷🇺 Русский | [🇬🇧 English](Deployment-en)

> Источники: `deploy/deploy.sh`, `deploy/DEPLOY.md`, `docs/ops-runbook.md`. Прод: VPS (Timeweb), `/opt/pca`, systemd-юнит `pca-api`.

## Прод-топология

| Компонент | Где | Как |
|---|---|---|
| API | `/opt/pca`, systemd `paca-api` | Node 22, `code/backend/dist`, порт 4000 за nginx |
| Frontend | `/opt/pca/frontend/dist` | статика, nginx отдаёт + SPA-fallback |
| SQLite | `/opt/pca/data/productcamp.sqlite` | WAL-режим; `data/` не в git |
| `.env` | `/opt/pca/.env` | все секреты (токен Метрики, ключи LLM, пароли демо) — **только на сервере** |
| Health | `GET /api/health` | `{"status":"ok","version":"…","build":"…"}` — гейт деплоя |
| Бэкапы | `/opt/pca/backups` | `deploy/backup.sh` (systemd timer), хранит 14 копий; `scripts/pull-backup.sh` забирает на локаль |

## Деплой вручную (deploy.sh)

```bash
SSH_KEY=~/.ssh/pca_deploy ./deploy/deploy.sh
# внутри: build → rsync dist (backend+frontend) на сервер → restart pca-api
#   → гейт: curl /api/health обязан вернуть версию сборки, иначе FAIL
```

Переменные: `SSH_HOST` (default `root@YOUR_SERVER_IP`), `SSH_PORT`, `SSH_PASS` (лучше ключ).

## CI/CD

`.github/workflows/`: `ci` (lint/format/typecheck/coverage/build), `e2e`, `security`, `pr-lint`, `review` (AI code-review на PR), `release.yml` (по тегу `v*.*.*`: verify → package → GitHub Release → deploy job). ⚠️ Пока Actions заблокирован биллингом — деплой выполняется вручную через `deploy.sh`, а `deploy-completer` добивает релизные коммиты.

## Релизы

SemVer + `CHANGELOG.md` + conventional commits. Релиз = патч-версия в `package.json` → `pnpm sync-versions` (обновляет версии в docs/README) → запись в CHANGELOG → тег `vX.Y.Z`. Последние релизы — [Релизы](Releases).

## Ops-рутина

| Задача | Как |
|---|---|
| Статус сервиса | `systemctl status pca-api`; `curl -s https://dashboardcamp.ru/api/health` |
| Логи | `journalctl -u pca-api -f` |
| Свежий бэкап | `ls -lt /opt/pca/backups | head`; локально: `./scripts/pull-backup.sh` |
| Восстановление БД | остановить `pca-api` → заменить `productcamp.sqlite` (+`-wal`, `-shm`) → старт |
| Обновить токен DataLens | `scripts/refresh-datalens-token.mjs` (через `yc iam create-token`, секреты только из env) |
| Ротация демо-паролей | см. [Безопасность](Security) |

## Локальная разработка

```bash
pnpm i && cp .env.example .env   # заполни METRIKA_OAUTH_TOKEN / COUNTER_ID
./run.sh                          # миграции → sync → API :4000 → UI :5173
pnpm --filter @pca/backend dev    # только API
pnpm test:ci                      # все гейты (см. Тесты)
```
