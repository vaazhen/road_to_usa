---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — Architecture

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## Модели и границы

1. Чем architecture отличается от структуры пакетов?
2. Как определить bounded context через язык, данные и ownership?
3. Что такое aggregate invariant и почему транзакционная граница часто совпадает с aggregate?
4. Чем entity, value object, domain service и application service отличаются?
5. Когда modular monolith лучше microservices?
6. Какие coupling и operational costs добавляет microservice split?
7. Как выбрать service boundary без распределённого монолита?
8. Чем hexagonal, clean и onion architecture сходны и различаются?
9. Как dependency inversion защищает domain от infrastructure?
10. Что должно находиться в ADR и когда решение пересматривать?

## Patterns и trade-offs

11. Когда CQRS полезен, а когда создаёт лишнюю сложность?
12. Когда Event Sourcing оправдан и какие проблемы replay/schema evolution он создаёт?
13. Как outbox связан с domain events и integration events?
14. Чем choreography и orchestration отличаются организационно и технически?
15. Как anti-corruption layer защищает bounded context?
16. Когда shared database допустима между модулями или сервисами?
17. Как избежать anemic domain model без чрезмерного DDD?
18. Как архитектура влияет на testability и deployment independence?
19. Какие признаки overengineering видны в design review?
20. Как управлять evolutionary architecture через fitness functions?

## Leadership architecture

21. Как провести architecture review без вкусовщины?
22. Как доказать необходимость миграции количественными данными?
23. Как разбить крупный рефакторинг на reversible steps?
24. Как управлять technical debt как портфелем рисков?
25. Как выбрать build vs buy?
26. Как договориться о стандартах между командами, не создавая central bottleneck?
27. Расскажи о решении, которое ты отменил после новых данных.
28. Как обеспечивать ownership после передачи системы другой команде?
29. Какие архитектурные метрики полезны, а какие создают ложную точность?
30. Как подготовить deprecation и migration plan для публичного API?

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
