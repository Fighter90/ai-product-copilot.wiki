# Security

[🇷🇺 Русский](Security) | 🇬🇧 English

> Principle: **secrets live only in the server `.env` and the local environment — never in the repository** (history included).

## Where each secret lives

| Secret | Lives in | Never in |
|---|---|---|
| `METRIKA_OAUTH_TOKEN`, `METRIKA_BACKUP_*` | `/opt/pca/.env` (prod), local `.env` | git |
| LLM keys (OpenRouter/Anthropic/…) | `ai_providers` DB (encrypted with the app secret), entered in admin, masked in UI (`sk-a****`) | git, logs |
| `DATALENS_IAM_TOKEN` | `/opt/pca/.env`, refreshed by `scripts/refresh-datalens-token.mjs` (token created by `yc` on the fly) | git |
| Demo account passwords | `/opt/pca/.env` (`DEMO_*_PASSWORD`) + scrypt hashes in `users` | git |
| Deploy SSH key | local `~/.ssh/pca_deploy` | git |
| `APP_SECRET` (provider-key encryption) | `/opt/pca/.env` | git |

## What .gitignore guarantees

`.env`, `.env.local`, `/data/*` (SQLite, backups, reports, exports) are excluded; only `.gitkeep` markers are in the repo. `.env.example` contains only `YOUR_*_HERE` placeholders.

## Password rotation (runbook)

Demo passwords are stored as `scrypt$16384$saltB64$hashB64` (`code/backend/src/security/crypto.ts`). Seeding creates a demo user **only if it does not exist**, so changing `.env` does not change an existing account's password. Rotation order:

```bash
# 1. new password + hash (same scheme!)
node -e "const {scryptSync,randomBytes}=require('crypto');const h=p=>{const s=randomBytes(16);return 'scrypt\$16384\$'+s.toString('base64')+'\$'+scryptSync(p,s,64,{N:16384}).toString('base64')};console.log(h(process.argv[1]))" 'NewPassword!'
# 2. update users.password_hash (via an SQL file, not shell interpolation of $!)
#    and DELETE FROM sessions WHERE user_id IN (demo users)
# 3. sync /opt/pca/.env (DEMO_*_PASSWORD) — for future re-seeds
# 4. verify: old password → 401, new → 200 (POST /api/auth/login)
```

Lesson from 2026-11-18: passwords that ever reached a commit are compromised even after the files are deleted — only rotation fixes that.

## Pre-publication repo audit (checklist)

1. `git grep` over the tree and the whole history: key patterns (`sk-or-v1`, `sk-ant-api`, `y0_`, `AKIA`, `xox`, `BEGIN … PRIVATE KEY`), passwords (`password\s*[:=]\s*'…'`), server IPs.
2. `git log --all --diff-filter=A --name-only` — `.env`, `*.sqlite`, `*.key` were never committed.
3. Workflows — only `secrets.*` names, no values.
4. QA artifacts (scripts/reports with credentials) — removed from the repo, stored outside git.

Status as of 2026-11-18: HEAD is clean (env variables instead of hardcode, IP placeholders, QA artifacts removed), demo passwords rotated.

## Prod hardening (short)

- nginx: only 80/443, HSTS, SPA-fallback; the API is not exposed directly
- systemd: non-root user, `Restart=always`
- passwords: scrypt (N=16384, keylen=64); sessions: HttpOnly cookie, revoked on password change
- audit log of all admin actions; single-attempt login limits
