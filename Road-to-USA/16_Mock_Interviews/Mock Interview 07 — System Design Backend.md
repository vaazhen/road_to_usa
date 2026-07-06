---
type: mock
status: active
updated: 2026-07-05
---

# Mock Interview 07 — System Design Backend

## Цель

Проверить, можешь ли ты проектировать систему через требования, ограничения, данные, consistency, scaling и операционную модель.

## Структура ответа

1. Уточнить functional requirements.
2. Уточнить non-functional requirements.
3. Capacity estimation.
4. API contract.
5. Data model.
6. High-level architecture.
7. Consistency and failure handling.
8. Scaling bottlenecks.
9. Observability and operations.
10. Trade-offs and alternatives.

## Design prompts

Выбери один кейс и проведи дизайн за 45 минут:

1. [[09_System_Design/Payment System Design|Payment System Design]]
2. [[09_System_Design/Booking System Design|Booking System Design]]
3. [[09_System_Design/Notification System Design|Notification System Design]]
4. [[09_System_Design/Messenger System Design|Messenger System Design]]
5. [[09_System_Design/Rate Limiter Design|Rate Limiter Design]]

## Follow-ups

- Что будет при x10 traffic?
- Где single point of failure?
- Что будет при partial failure downstream?
- Где нужна идемпотентность?
- Как откатить релиз?
- Какие SLI/SLO задашь?
- Какие данные можно потерять, а какие нельзя?

## Связанные заметки

- [[09_System_Design/System Design Master Map|System Design Master Map]]
- [[09_System_Design/API Design|API Design]]
- [[09_System_Design/Capacity Estimation|Capacity Estimation]]
- [[09_System_Design/Caching Strategy|Caching Strategy]]
- [[09_System_Design/SQL vs NoSQL Choice|SQL vs NoSQL Choice]]
- [[21_Question_Bank/System Design - вопросы|System Design — вопросы]]
