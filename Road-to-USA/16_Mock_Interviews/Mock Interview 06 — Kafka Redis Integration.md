---
type: mock
status: active
updated: 2026-07-05
---

# Mock Interview 06 — Kafka / Redis / Integration

## Цель

Проверить distributed systems thinking: delivery semantics, idempotency, offsets, caching, retries, backoff, consistency.

## Основной блок

1. Kafka topic, partition, offset, consumer group — объясни через модель данных.
2. At-most-once, at-least-once, exactly-once — что реально гарантируется?
3. Когда commit offset делать до обработки, после обработки, батчем?
4. Что такое idempotent producer и idempotent consumer?
5. Как обработать duplicate event?
6. Outbox pattern: какую проблему решает?
7. Saga: choreography vs orchestration.
8. Retry topic, DLQ, poison message — когда что выбирать?
9. Redis cache-aside: где ломается consistency?
10. Cache stampede, penetration, avalanche — защита.
11. Circuit breaker, timeout, retry, backoff — как не устроить retry storm?

## Production case

Consumer lag растёт, бизнес жалуется на задержку обработки заказов. CPU нормальный. Что проверяешь?

Ожидаемые направления:

- rate input/output;
- partitions vs consumer instances;
- slow handler/downstream;
- batch size/poll interval;
- commit strategy;
- rebalance;
- poison messages;
- DB locks;
- retries;
- metrics по lag per partition.

## Связанные заметки

- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]
- [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]
- [[08_Integration_Kafka_Redis/Kafka Offsets|Kafka Offsets]]
- [[08_Integration_Kafka_Redis/Kafka Partitions and Consumer Groups|Kafka Partitions and Consumer Groups]]
- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]
- [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]
- [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]
- [[21_Question_Bank/Integration - вопросы|Integration — вопросы]]
