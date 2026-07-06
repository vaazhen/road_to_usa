---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — System Design

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## Процесс и оценки

1. Какие functional и non-functional requirements нужно уточнить до схемы?
2. Как оценить QPS, storage, bandwidth и peak factor за 5 минут?
3. Как определить critical path и error budget?
4. Когда strong consistency действительно обязательна?
5. Как выбрать SQL, key-value, document, search и object storage?
6. Как выбрать sync request, queue или event stream?
7. Какие данные должны быть source of truth?
8. Как моделировать multi-tenancy и tenant isolation?
9. Как учитывать data retention, GDPR/PII и audit trail?
10. Как объяснить trade-off, не превращая ответ в список технологий?

## Scalability и reliability

11. Чем horizontal scaling отличается от partitioning?
12. Как load balancer выбирает endpoint и что делать с sticky sessions?
13. Как предотвратить cache inconsistency и thundering herd?
14. Как спроектировать rate limiter: token bucket, sliding window, distributed state?
15. Что происходит при partial failure между сервисами?
16. Как выбрать timeout hierarchy и retry policy?
17. Как обеспечить idempotency для payment/order API?
18. Как проектировать backpressure и admission control?
19. Как провести zero-downtime deployment и schema change?
20. Какие стратегии disaster recovery подходят: backup, replication, multi-region?

## Design prompts

21. Спроектируй payment processing с idempotency, ledger и reconciliation.
22. Спроектируй notification platform с email/SMS/push, priorities и retries.
23. Спроектируй messenger с ordering, offline delivery и unread counters.
24. Спроектируй booking system, предотвращающий двойное бронирование.
25. Спроектируй URL shortener и объясни key generation.
26. Спроектируй distributed rate limiter.
27. Спроектируй file upload pipeline с antivirus scan и asynchronous processing.
28. Спроектируй audit log, который нельзя незаметно изменить.
29. Спроектируй feature flag service с low-latency reads.
30. Спроектируй search/autocomplete service.
31. Для любого дизайна назови SLI, alerts, runbook и rollback strategy.
32. Как изменится дизайн при росте нагрузки в 100 раз?

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
