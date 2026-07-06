---
type: mock
status: active
updated: 2026-07-05
---

# Mock Interview 08 — Production Incident

## Цель

Проверить production maturity: стабилизация, диагностика, коммуникация, root cause, prevention.

## Incident prompt

В 11:05 после релиза выросла ошибка 5xx с 0.1% до 8%, p99 latency поднялся с 300 ms до 7 s. Бизнес жалуется, часть платежей зависла в `PROCESSING`. Что делаешь первые 30 минут?

## Ожидаемый порядок

1. Зафиксировать severity и impact.
2. Назначить incident commander.
3. Стабилизировать: rollback/feature flag/rate limit/scale/degrade.
4. Проверить dashboards: RED/USE, error rate, latency, saturation.
5. Сопоставить с deploy/config/db migration/downstream.
6. Проверить logs/traces по correlation id.
7. Проверить DB locks/slow queries/connection pool.
8. Проверить Kafka lag/retry/DLQ.
9. Обеспечить customer/business communication.
10. После стабилизации — RCA и prevention.

## Follow-ups

- Когда rollback опасен?
- Что делать с зависшими платежами?
- Как отличить root cause от contributing factor?
- Какие alert rules надо изменить после incident?
- Какие тесты добавить?

## Связанные заметки

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Playbook]]
- [[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]]
- [[12_Observability_Production/SLI SLO SLA|SLI SLO SLA]]
- [[12_Observability_Production/Structured Logging|Structured Logging]]
- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]
- [[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]]
