---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — Spring Enterprise

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## Container, beans, AOP

1. Как Spring строит `ApplicationContext` от configuration metadata до готовых singleton beans?
2. Какие этапы bean lifecycle важны для `BeanPostProcessor` и proxy creation?
3. Почему constructor injection предпочтительнее field injection?
4. Как Spring Boot autoconfiguration выбирает конфигурацию через conditions?
5. Как диагностировать, почему autoconfiguration не сработала?
6. Чем JDK dynamic proxy отличается от CGLIB proxy?
7. Почему self-invocation обходит proxy-based AOP?
8. Как порядок аспектов влияет на transactions, security и retries?
9. Какие проблемы создаёт тяжёлая логика в `@PostConstruct`?
10. Как circular dependency возникает и почему её лучше исправить архитектурно?

## Transactions и persistence

11. Что реально делает `@Transactional` от входа в proxy до commit/rollback?
12. Как propagation `REQUIRED`, `REQUIRES_NEW` и `NESTED` отличаются физически?
13. Почему checked exception по умолчанию не вызывает rollback и как это изменить?
14. Что такое rollback-only и когда возникает `UnexpectedRollbackException`?
15. Почему внешние HTTP-вызовы внутри DB transaction опасны?
16. Как `readOnly` влияет на Spring, Hibernate и БД, и почему это не security boundary?
17. Когда JPA flush происходит и чем flush отличается от commit?
18. Что такое persistence context и dirty checking?
19. Как диагностировать и устранить N+1 без создания Cartesian explosion?
20. Как connection pool size связан с transactions, virtual threads и `REQUIRES_NEW`?

## Web, security, reactive, testing

21. Опиши Spring MVC request lifecycle от socket/container до controller и response.
22. Чем filter, interceptor, controller advice и AOP различаются?
23. Как authentication и authorization проходят через Spring Security filter chain?
24. Чем OAuth 2.0 и OIDC отличаются? Какие роли участвуют в authorization code flow?
25. Какие угрозы возникают при JWT: key rotation, revocation, audience, clock skew?
26. Когда WebFlux даёт преимущество, а когда добавляет сложность без выигрыша?
27. Что произойдёт при blocking JDBC call внутри Reactor event loop?
28. Как работают backpressure и schedulers в Reactor?
29. Как разделить unit, slice, integration, contract и end-to-end tests?
30. Когда использовать Testcontainers и как сократить стоимость тестового контура?
31. Как Actuator, Micrometer и OpenTelemetry связываются в production observability?
32. Спроектируй graceful shutdown Spring Boot сервиса с HTTP и Kafka consumer.

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
