---
type: roadmap
status: active
updated: 2026-07-05
---

# Code Tasks Roadmap

## Цель

Не «решить LeetCode», а научиться писать и объяснять код без IDE-магии: корректность, сложность, API contracts, tests, concurrency, SQL и refactoring.

## Пять типов задач

1. **Core algorithms** — collections, strings, maps, trees, graphs.
2. **Java design** — immutable objects, generics, streams, exceptions, API design.
3. **Concurrency** — race condition, bounded executor, cancellation, cache.
4. **Backend** — REST validation, transactions, idempotency, retries, Kafka consumer.
5. **Data/debug** — SQL, query plans, logs, thread/heap dump interpretation.

## Недельная норма

- 2 короткие задачи по 30–45 минут;
- 1 задача по Java design/refactoring;
- 1 SQL/debug task;
- раз в две недели — 60-минутная задача без AI и без готового шаблона.

## Протокол решения

1. Уточни contract и edge cases.
2. Назови brute-force вариант.
3. Выбери data structures.
4. Оцени time/space complexity.
5. Напиши код.
6. Добавь tests на normal, boundary и failure cases.
7. Объясни trade-offs вслух.
8. После проверки перепиши только действительно слабые места.

## Матрица на 90 дней

| Категория | Количество | Примеры |
|---|---:|---|
| Collections / strings / maps | 25 | LRU, grouping, dedup, interval merge |
| Trees / graphs | 15 | traversal, dependency graph, cycle detection |
| Java API / refactoring | 15 | immutable model, parser, strategy, validation |
| Concurrency | 12 | bounded queue, cancellation, race, cache |
| SQL | 15 | joins, window functions, top-N, gaps, aggregation |
| Spring / integration | 10 | transaction boundary, idempotency, retry, outbox |
| Debugging | 8 | thread dump, GC symptom, slow query, logs |

## Definition of Done

- [ ] Решение компилируется и имеет tests.
- [ ] Могу объяснить сложность.
- [ ] Обработаны edge cases.
- [ ] Нет скрытого shared mutable state.
- [ ] Могу предложить альтернативу.
- [ ] Через неделю решаю ключевую часть повторно без подсказки.

## Репозиторий

```text
interview-labs/
  java-core/
  concurrency/
  jvm-diagnostics/
  spring/
  sql/
  system-design/
  production-cases/
```

Каждая задача: `README` с условием и reasoning, production-quality code, tests и короткий postmortem.
