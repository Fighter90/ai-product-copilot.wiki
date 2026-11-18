# Рой агентов

🇷🇺 Русский | [🇬🇧 English](Swarm-en)

> Источник: `scripts/swarm/README.md`. Запуск: `node scripts/swarm/orchestrator.mjs --max 1` (из корня репо). Задача берётся из Linear (workspace `analitics-platform`, команда **ANA**, state **Todo** + метка **`swarm`**).

## Идея

Детерминированный конечный автомат (Node, **без LLM**) гоняет задачу по полному циклу разработки: claim → разработка → тесты → ревью → документация → релиз (PR → CI → merge → версия → CHANGELOG → тег → GitHub Release → деплой). Оркестратор **никогда не решает, какой код писать** — он управляет git/pnpm/gh и передаёт контекст LLM-ролям через `opencode run --auto`.

## Роли

| Роль | На чём | Делает |
|---|---|---|
| **Orchestrator** | Node, без LLM | FSM: pick, ветка `swarm/ana-xxx`, воркеры, парсинг маркеров (`SWARM_PICK::`, `VERDICT:`, `DEV_SUMMARY:`), git/gh/pnpm |
| **Clerk** | LLM | Единственный, кто трогает Linear: claim → In Progress, Done/Canceled + evidence |
| **Executor** | LLM | Реализует issue red-first на ветке; коммитит; печатает `DEV_SUMMARY: status: …` |
| **Tester** | **без LLM** | Гейты `pnpm test:ci` (lint+format+typecheck+coverage 100%+build+node --test); красный прогон возвращает хвост вывода executor'у |
| **Reviewer** | LLM, **свежий контекст** | Видит ТОЛЬКО diff и issue (не рассуждения executor'а). Вердикт `VERDICT: ACCEPT/RETURN` (≤3 раунда) |
| **Documenter** | LLM | changelog-буллеты (RU) + «Намеренно не изменено» + `STORY:` |
| **Release manager** | без LLM | PR → checks → squash-merge → patch-версия → sync-versions → CHANGELOG → main CI → тег → Release → деплой → health-гейт |

## Цикл

```
Linear(Todo+swarm) → clerk: claim → In Progress
  → executor: red-first код на ветке
  → tester: pnpm test:ci (без LLM)
  → reviewer: ACCEPT → дальше; RETURN → назад к executor (≤3 раунда)
  → documenter: changelog + STORY
  → release manager: PR → merge → v3.4.x → CHANGELOG → тег → Release → деплой → health
  → clerk: Linear Done + evidence; ветка удалена
```

## Изоляция и предохранители

- Все операции — в выделенном worktree `.swarm-worktree/` (пользовательское дерево и его `data/` не трогаются; гейты в чистом worktree детерминированы).
- Захватываются только Todo+`swarm`; `--max N` (задач за запуск), `--dry-run`, `--no-release` (стоп после ACCEPT), `--rounds N`.
- `.task-board/lock` блокирует второй экземпляр; любая ошибка → клерк комментирует «⚠️ Swarm failed at <step>», issue остаётся In Progress, ветка сохраняется.

## Известные грабли (не переоткрывать)

- `git push` ветки без upstream тихо не работает — пушь явно.
- Не запускать рой не с `main`; `checkout -B` пересоздаёт ветки задач; reflog спасает потерянные коммиты.
- Клерк может эхом напечатать шаблон с плейсхолдерами `<…>` — парсер отвергает (регресс-тест `orchestrator.test.mjs`).
- Ревьюер обязан быть «свежим» — никогда не получать рассуждения executor'а.
- Чужие оркестраторы (другие проекты на той же Linear-workspace) могут клеймить ANA-задачи — сиделка (`babysitter`) свипает stale-клеймы, когда наш оркестратор не запущен.

## Регресс

Финальные прогоны — 6 параллельных агентов по зонам (гость/лендинг, роли/админка, обзор/KPI, воронка/цели, отчёты/сверка, CRUD/B2B) × RU/EN × мобайл + операторская верификация каждого FAIL-кандидата на живом проде.
