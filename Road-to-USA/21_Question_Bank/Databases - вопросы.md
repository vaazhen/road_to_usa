---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — Databases

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## SQL, indexes, query plans

1. Как B-tree index организует поиск и какие операции он ускоряет?
2. Почему порядок колонок composite index важен?
3. Когда partial, covering/expression index полезнее обычного?
4. Почему функция над индексированной колонкой может сделать условие non-sargable?
5. Как читать `EXPLAIN ANALYZE`: estimated vs actual rows, loops, buffers и timing?
6. Что означают nested loop, hash join и merge join? Когда каждый хорош?
7. Почему index scan иногда хуже sequential scan?
8. Как статистика и cardinality estimation влияют на план?
9. Как диагностировать slow query, не добавляя индекс вслепую?
10. Какие write-cost и storage-cost создают лишние индексы?

## Transactions, MVCC, locks

11. Что такое ACID на уровне реальной СУБД, а не аббревиатуры?
12. Как PostgreSQL MVCC представляет версии строк?
13. Чем snapshot isolation отличается от serializable?
14. Разбери dirty read, non-repeatable read, phantom, lost update, write skew.
15. Как `SELECT FOR UPDATE` меняет поведение конкурирующих транзакций?
16. Как возникает deadlock в БД и как читать deadlock report?
17. Почему long-running transaction мешает vacuum и увеличивает bloat?
18. Как optimistic и pessimistic locking отличаются?
19. Когда idempotency key лучше DB lock?
20. Как выбрать transaction boundary для бизнес-операции с внешним сервисом?

## Scaling и operations

21. Чем physical и logical replication отличаются?
22. Как replication lag влияет на read-after-write consistency?
23. Как выбрать partition key и какие проблемы создаёт skew?
24. Чем partitioning отличается от sharding?
25. Как выполнить zero-downtime schema migration по expand/contract?
26. Почему connection pool не должен автоматически равняться числу потоков?
27. Как диагностировать pool exhaustion и connection leak?
28. Когда MongoDB подходит лучше PostgreSQL, а когда нет?
29. Что такое inverted index в Elasticsearch/OpenSearch?
30. Как shard count, refresh interval и mappings влияют на search cluster?
31. Как обеспечить backup restore test, а не только наличие backup?
32. Составь план расследования DB CPU 100% после релиза.

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
