# Архитектура

🇷🇺 Русский | [🇬🇧 English](Architecture-en)

> Полный гид по папкам — `docs/project-structure.md`; модель БД — [Модель данных](Data-Model).

## Высокоуровневый поток

```
./run.sh
  ├─ миграции (SQLite, без Docker — ADR-002)
  ├─ pnpm sync      Метрика Reporting API → raw_responses → channel_stats/…  (ETL)
  ├─ Fastify API    :4000  /api/*  (Swagger на /docs)
  └─ React UI       :5173  Vite, TanStack Query
                                │
                 ReportSnapshotBuilder (immutable snapshot)
                                │
                    ┌───────────┴───────────┐
                 DOCX (docx)            PDF (puppeteer)
              docx/determinize        pdf/determinize
              — один snapshotId → байт-идентичные файлы
```

## Монорепо (pnpm workspaces)

| Путь | Пакет | Что внутри |
|---|---|---|
| `code/frontend` | `@pca/frontend` | React 18 + Vite, страницы `src/routes/*`, фичи `src/pages/app/*`, графики `src/components/charts/*` (обёртка ECharts с темами light/dark), i18n `src/i18n/dict.ts` (RU/EN, 1000+ ключей) |
| `code/backend` | `@pca/backend` | Fastify 5, `src/routes/*` (auth, report, hypotheses, decisions, b2b, settings, live, admin…), `src/report/*` (snapshot-builder, docx/, pdf/, chart-renderer, ai-insights), `src/metrika/*` (клиент Reporting API), `src/db/` (better-sqlite3, миграции + repository pattern), `src/live/` (pc-goals воронка), `src/auth/` (scrypt, сессии) |
| `code/shared` | `@pca/shared` | Типы (`ReportSnapshot`, `Hypothesis`, `ICE_CONFIG`), секции отчёта (единый источник для DOCX/PDF/UI), валидация гипотез, утилиты агрегации |

## Backend: ключевые маршруты (сводка)

| Маршрут | Назначение |
|---|---|
| `POST /api/auth/login` · `POST /api/auth/logout` · `GET /api/auth/me` | Сессии (cookie `pca_session`, HttpOnly), пароли scrypt |
| `GET /api/overview` | Герой-статус, KPI-плитки, дайджест, weak spots, UTM |
| `GET /api/channels` · `/api/traffic` · `/api/behavior` · `/api/funnel` | Разрезы каналов, Sankey/UTM, поведение, воронка |
| `GET /api/kpi` · `/api/goals` | KPI-план → факт, цели Метрики, what-if |
| `GET /api/live` · `/api/live/funnel` | Live-счётчики и pc-goals воронка участника |
| `POST /api/report/build` · `GET /api/report/download/:id/:format` · `GET /api/report/snapshots` | Сборка immutable-снапшота, экспорт DOCX/PDF (?lang=ru|en), история |
| `POST /api/report/insights` | AI-анализ снапшота (цепочка провайдеров) |
| `GET/POST/PATCH/DELETE /api/hypotheses` · `/api/decisions` | Гипотезы (problem/solution) и Decision Log |
| `GET/POST/PATCH/DELETE /api/b2b` | B2B-сделки (ручной ввод, канбан + таблица) |
| `GET/PUT /api/settings` · admin: `/api/admin/*` | Настройки, пользователи, AI-провайдеры, журнал действий |

## Отчёт: детерминированный рендер

1. `POST /api/report/build` строит `ReportSnapshot` (весь контекст периода в одном JSON: KPI, каналы, воронка, поведение, B2B, маркетинг-недели, geo/device, страницы) и сохраняет в `report_snapshots` (`generated_at`, `payload`). Снапshot **неизменяемый**.
2. Рендер: `buildDocx(snapshot, locale)` / `buildPdf(snapshot, locale)`. Графики рендерятся **один раз** из снапшота (`renderReportCharts`) и вкладываются в оба формата одинаково.
3. Детерминизм: `docx/determinize.ts` и `pdf/determinize.ts` прошивают даты из `generatedAt` снапшота (DOCX core-properties; PDF `/CreationDate`/`/ModDate`). Тесты проверяют байт-идентичность двух экспортов одного снапшота.
4. i18n: `?lang=en` — EN-обвязка и EN-секции; файл получает суффикс `-en`.

## AI-анализ

`ai-insights.ts`: промпт собирается из снапшота (без «додумываний» — только числа снапшота), ответ структурируется по секциям ГОСТ-отчёта. Цепочка провайдеров настраивается в админке (`ai_providers`), неуспешный провайдер исключается, используется следующий. Атрибуция (`aiGeneratedBy`) фиксируется в UI. Использование логируется в `ai_usage`.

## Frontend: структура страницы

`routes/<page>.tsx` = композиция виджетов из `pages/app/*`; данные — TanStack Query с ключами по периоду/сегменту; графики — `EChart` (lazy-загрузка echarts ~1.1MB), темы через `applyLabelStyle` (light/dark); i18n — `useT()`; сегмент B2C/B2B влияет на состав плиток (в B2B цель 300 скрыта с пояснением).

## Принятые архитектурные решения (ADR)

`docs/decisions/` — нумерованные ADR: 002 (SQLite без Docker), 005 (ICE — произведение), 006 (100% coverage) и др. Новые зависимости вне зафиксированного стека — только через ADR.
