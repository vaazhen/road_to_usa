---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — Kafka, Redis и Integration

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## Kafka

1. Как partition, leader, replica и ISR связаны с durability?
2. Как key определяет ordering и distribution?
3. Как consumer group назначает partitions и что происходит при rebalance?
4. Чем eager и cooperative rebalancing отличаются?
5. Когда offset commit до обработки и после обработки создаёт потери или дубли?
6. Что реально означают at-most-once, at-least-once и exactly-once?
7. Как idempotent producer и transactions работают вместе?
8. Почему Kafka transaction не делает внешнюю БД частью одной атомарной операции?
9. Как outbox pattern закрывает dual-write problem?
10. Как проектировать idempotent consumer и хранить deduplication state?
11. Как schema evolution ломает consumers и как использовать compatibility rules?
12. Какие метрики нужны для consumer lag, rebalance, throughput и broker health?

## Redis и resilience

13. Когда cache-aside подходит, а какие race conditions он создаёт?
14. Как бороться с cache stampede, penetration и avalanche?
15. Почему TTL jitter полезен?
16. Как решить проблему stale cache после DB update?
17. Когда distributed lock на Redis безопасен, а когда нет?
18. Какие последствия eviction policy для correctness?
19. Как hot key проявляется и какие варианты mitigation?
20. Чем timeout, retry, circuit breaker, bulkhead и rate limiter отличаются?
21. Почему retry без idempotency и backoff может усилить аварию?
22. Как выбирать retry budget и учитывать общий deadline?

## Protocols и distributed workflows

23. Когда gRPC лучше REST и какие operational costs добавляет?
24. Как deadlines и cancellation должны распространяться между сервисами?
25. Чем WebSocket отличается от SSE и long polling?
26. Когда RabbitMQ удобнее Kafka?
27. Как saga choreography отличается от orchestration?
28. Какие compensating actions нельзя считать настоящим rollback?
29. Как trace context проходит через HTTP, Kafka и async callbacks?
30. Как спроектировать poison message handling и DLQ без кладбища сообщений?
31. Как обеспечить graceful shutdown consumer без потери in-flight работы?
32. Разбери каскадный отказ: медленный downstream → retries → pool exhaustion.

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
