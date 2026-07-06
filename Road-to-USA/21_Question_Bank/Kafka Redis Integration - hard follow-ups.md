---
type: question-bank
status: active
updated: 2026-07-05
---

# Kafka Redis Integration - hard follow-ups

Сложные follow-up вопросы. Используй для mock-интервью и повторения.

## Kafka/Redis

1. Что произойдёт, если consumer записал в БД, но упал до commit offset?
2. Почему exactly-once в Kafka не означает exactly-once side effects во внешней БД?
3. Как выбрать message key и чем плох случайный key?
4. Почему consumer lag растёт, хотя CPU свободен?
5. Что такое rebalance storm и как его уменьшить?
6. Как outbox решает dual-write problem?
7. Где saga лучше distributed transaction?
8. Что такое cache stampede и как защититься?
9. Когда Redis cache становится source of inconsistency?
10. Что делать при Redis hot key?
