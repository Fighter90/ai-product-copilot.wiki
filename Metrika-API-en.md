# Metrika API (cheatsheet)

[🇷🇺 Русский](Metrika-API) | 🇬🇧 English

> Source: `docs/metrika-api-cheatsheet.md`. Client: `code/backend/src/metrika/`. OAuth token in `.env` (`METRIKA_OAUTH_TOKEN`), counter — `COUNTER_ID`.

## What we pull

Reporting API (aggregates), no Logs API/raw hits (ADR: out of MVP scope). The full report set from cheatsheet §5.4:

| Report | Provides | Mart |
|---|---|---|
| traffic | daily visits by sources | `channel_stats` |
| sources (utmed) | source/medium/campaign | `utm_stats` |
| geo, devices | countries, devices | `geo_device_stats` |
| behavior | bounce, depth, time per page | `page_stats` |
| entry/exit pages | entry/exit | `page_stats`/`exit_page_stats` |
| goals | goal reaches (reg_step1 etc.) | `goals` + marts |
| e-commerce | purchases (paid tickets) | payments |

## Key ETL rules

1. **Day-by-day chunking**: each request covers one day (`date_from=date_to`), otherwise Metrika returns aggregates with attribution distortion. Retro backfill: `scripts/backfill-365.sh`.
2. **Raw first**: the response is stored into `raw_responses` (request hash + dates) before parsing.
3. **Goal archiving**: goals older than the threshold (`ARCHIVED_GOAL_ID_THRESHOLD`) go to «archived», separate from live ones.
4. **Token**: OAuth token of a Yandex account with access to the counter; backup account — `METRIKA_BACKUP_*` (the client automatically retries under the backup token).
5. **Quotas**: Reporting API limits; sync runs sequentially with pauses; a repeated sync is safe (appends history).

## Goals

| Funnel role | Meaning |
|---|---|
| visits | all counter visits by default |
| `reg_open` | «Opened registration» (pc-goals JS event) |
| `cart_open` | «Opened cart» |
| `reg_step1` | «Left contacts (order)» — an **application**, not a payment |
| payment | e-commerce purchase / paid ticket; B2B — manually |

Auto-detect: `GOAL_ID=0` → the primary payment goal is picked automatically (`goal-classifier.ts`).

## Common pitfalls

- Today's data arrives with a lag — the default sync is «yesterday and earlier».
- `(none)` in utm_source — direct/unmarked traffic; UTM coverage ~31–32% is normal.
- Changing the goal set retroactively affects only NEW syncs; report snapshots freeze the context at build time.
