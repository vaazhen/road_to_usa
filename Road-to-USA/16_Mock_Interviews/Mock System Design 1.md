---
type: mock
status: todo
mock_id: system-design-1
updated: 2026-07-05
---

# Mock System Design 1 — Distributed Rate Limiter

## Prompt

Спроектируй rate limiter для публичного API: 2 млн RPS, лимиты per user и per tenant, multi-region.

## Обязательная структура

1. Requirements и out of scope.
2. Capacity estimation.
3. API и data model.
4. High-level architecture.
5. Critical path.
6. Consistency и idempotency.
7. Failure handling.
8. Scaling.
9. Security.
10. Observability и operations.

## Pressure follow-ups

- Нагрузка выросла в 10 раз.
- Один регион недоступен.
- Downstream отвечает 20 секунд.
- Событие доставлено дважды.
- Schema migration нужно сделать без downtime.
- Как откатить ошибочный релиз?

## Оценка

| Критерий | Балл 0–5 | Комментарий |
|---|---:|---|
| Requirements | | |
| Capacity | | |
| API / data model | | |
| Critical path | | |
| Reliability | | |
| Security | | |
| Observability | | |
| Trade-offs | | |

## Разбор

- Самая сильная часть:
- Самая слабая часть:
- Что переделать:
- Повторный mock:
