# Тесты и гейты

🇷🇺 Русский | [🇬🇧 English](Testing-en)

> Источник: `docs/testing-strategy.md`, ADR-006. Цель — **100% покрытие** (entry/bootstrap-файлы исключены, на остальном порог 100% в CI).

## Пирамида

| Уровень | Инструмент | Что покрывает | Примеры |
|---|---|---|---|
| Unit | vitest | чистые функции, математика, валидация | `lib/funnel.test.ts` (boundary-калибровки меток ECharts), `shared/format-goal` |
| Functional/Integration | vitest + реальная SQLite | репозитории, API через `app.inject` (Fastify), миграции | `routes/report.test.ts`, `db/repositories/*.test.ts` |
| Component | vitest + Testing Library | React-страницы: рендер, валидация форм, моки API | `routes/funnel.test.tsx`, `pages/app/Decisions.test.tsx` |
| E2E | Playwright | критические сценарии на живом стеке | `.github/workflows/e2e.yml` |
| Acceptance | чек-листы §14 | критерии приёмки итераций | `docs/` |

## Гейты (`pnpm test:ci`)

```
lint (eslint --max-warnings=0)
→ format:check (prettier)
→ typecheck (tsc --noEmit, strict)
→ coverage: unit+functional+component (порог 100% по stmts/branch/funcs/lines)
→ build (backend + frontend + shared)
→ node --test scripts/swarm/ (FSM-парсеры роя)
```

Все гейты обязаны быть зелёными перед merge; CI повторяет их на PR и на main.

## Культура

- **Red-first**: executor роя пишет падающий тест до кода (возврат от Tester'а содержит хвост вывода).
- **Каждая итерация — с тестами**: фича без тестов не считается сделанной.
- **Регресс на проде**: после релизов — прогон 6 зон × RU/EN × мобайл (скрины фейлов в `/tmp/ui-test-screens/`), каждый FAIL-кандидат верифицируется оператором до постановки в Linear.
- **Паттерны**: boundary-тесты калибруют оценки (например, trapezoid-estimate воронки), «детерминизм» (sha256 двух экспортов), «пустые строки не уходят в API», «заявка ≠ оплата».

## Полезные команды

```bash
pnpm test:ci                        # все гейты разом
pnpm --filter @pca/frontend exec vitest run src/routes/funnel.test.tsx
pnpm coverage                       # полный прогон с покрытием
pnpm --filter @pca/backend exec vitest -u   # обновить снапшоты (осознанно!)
```
