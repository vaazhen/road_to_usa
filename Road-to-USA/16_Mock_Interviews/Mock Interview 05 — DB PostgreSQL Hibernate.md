---
type: mock
status: active
updated: 2026-07-05
---

# Mock Interview 05 — DB / PostgreSQL / Hibernate

## Цель

Проверить способность думать о данных: индексы, планы, isolation, locks, consistency, ORM pitfalls.

## Основной блок

1. Как выбрать индекс под query?
2. Composite index: почему порядок колонок важен?
3. Что показывает `EXPLAIN ANALYZE`?
4. MVCC: как PostgreSQL даёт concurrent reads/writes?
5. Isolation anomalies: dirty read, non-repeatable read, phantom, write skew.
6. Почему Repeatable Read в PostgreSQL не равен ANSI Repeatable Read в бытовом понимании?
7. Lock wait vs deadlock — разница.
8. Репликация: read replica lag и consistency проблемы.
9. Partitioning: когда помогает, когда создаёт operational cost?
10. Hibernate dirty checking, first-level cache, lazy loading.
11. N+1: как найти в логах и метриках?

## Production case

После добавления фильтра в API запрос стал выполняться 8 секунд вместо 50 ms. Что делаешь?

Ожидаемые направления:

- снять query и bind parameters;
- `EXPLAIN (ANALYZE, BUFFERS)`;
- проверить selectivity;
- проверить index usage;
- оценить cardinality/statistics;
- проверить ORM-generated SQL;
- добавить/изменить индекс;
- рассмотреть pagination, covering index, materialized view, denormalization.

## Связанные заметки

- [[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]]
- [[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]]
- [[07_Databases/MVCC|MVCC]]
- [[07_Databases/Transaction Isolation|Transaction Isolation]]
- [[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]]
- [[06_Spring_Enterprise/Hibernate N+1 Problem|Hibernate N+1 Problem]]
- [[21_Question_Bank/Databases - вопросы|Databases — вопросы]]
