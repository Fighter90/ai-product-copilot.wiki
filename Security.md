# Безопасность

🇷🇺 Русский | [🇬🇧 English](Security-en)

> Принцип: **секреты живут только в `.env` на сервере и в локальном окружении — никогда в репозитории** (включая историю).

## Где какие секреты

| Секрет | Где живёт | НЕ где |
|---|---|---|
| `METRIKA_OAUTH_TOKEN`, `METRIKA_BACKUP_*` | `/opt/pca/.env` (прод), локальный `.env` | в git |
| Ключи LLM (OpenRouter/Anthropic/…) | БД `ai_providers` (шифруются app-секретом), вводятся в админке, маскируются в UI (`sk-a****`) | в git, в логах |
| `DATALENS_IAM_TOKEN` | `/opt/pca/.env`, обновляется `scripts/refresh-datalens-token.mjs` (токен создаётся `yc` на лету) | в git |
| Пароли демо-аккаунтов | `/opt/pca/.env` (`DEMO_*_PASSWORD`) + scrypt-хэши в `users` | в git |
| SSH-ключ деплоя | локальный `~/.ssh/pca_deploy` | в git |
| `APP_SECRET` (шифрование ключей провайдеров) | `/opt/pca/.env` | в git |

## Что gitignore гарантирует

`.env`, `.env.local`, `/data/*` (SQLite, бэкапы, отчёты, выгрузки) — исключены; в репо только `.gitkeep`-маркеры. `.env.example` — только заглушки `YOUR_*_HERE`.

## Ротация паролей (ран(runbook))

Пароли демо-аккаунтов хранятся как `scrypt$16384$saltB64$hashB64` (`code/backend/src/security/crypto.ts`). Сидинг создаёт демо-юзеров **только если его нет**, поэтому смена `.env` не меняет пароль существующего аккаунта. Порядок ротации:

```bash
# 1. новые пароли + хэши (та же схема!)
node -e "const {scryptSync,randomBytes}=require('crypto');const h=p=>{const s=randomBytes(16);return 'scrypt\$16384\$'+s.toString('base64')+'\$'+scryptSync(p,s,64,{N:16384}).toString('base64')};console.log(h(process.argv[1]))" 'НовыйПароль!'
# 2. обновить users.password_hash (SQL-файлом, не через шелл-интерполяцию $!)
#    и DELETE FROM sessions WHERE user_id IN (демо-пользователи)
# 3. синхронизировать /opt/pca/.env (DEMO_*_PASSWORD) — для будущих пересидов
# 4. проверка: старый пароль → 401, новый → 200 (POST /api/auth/login)
```

Урок 2026-11-18: пароли, попавшие в коммиты, считаются скомпрометированными даже после удаления файлов — лечится только ротацией.

## Аудит перед публикацией репо (чек-лист)

1. `git grep` по дереву и по всей истории: паттерны ключей (`sk-or-v1`, `sk-ant-api`, `y0_`, `AKIA`, `xox`, `BEGIN … PRIVATE KEY`), пароли (`password\s*[:=]\s*'…'`), IP сервера.
2. `git log --all --diff-filter=A --name-only` — никогда не коммитились `.env`, `*.sqlite`, `*.key`.
3. Workflows — только `secrets.*` имена, без значений.
4. QA-артефакты (скрипты/отчёты с кредами) — из репо удалить, хранить вне git.

Статус на 2026-11-18: HEAD чист (env-переменные вместо хардкода, IP-плейсхолдеры, QA-артефакты удалены), демо-пароли ротированы.

## Харденинг прода (кратко)

- nginx: только 80/443, HSTS, SPA-fallback; API не светит наружу напрямую
- systemd: non-root user, `Restart=always`
- пароли: scrypt (N=16384, keylen=64); сессии: HttpOnly-cookie, отзыв при смене пароля
- audit log всех админ-действий; вход по одному attempts-лимиту
