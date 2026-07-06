---
type: question-bank
status: active
updated: 2026-07-05
---

# Spring Enterprise - hard follow-ups

Сложные follow-up вопросы. Используй для mock-интервью и повторения.

## Transactions/Security/JPA

1. Почему `@Transactional` не работает при self-invocation?
2. Когда `REQUIRES_NEW` может скрыть проблему consistency?
3. Почему нельзя держать DB transaction во время внешнего HTTP call?
4. Как `readOnly=true` влияет на Hibernate и БД?
5. Почему N+1 может не проявиться на dev dataset?
6. Чем отличается authentication от authorization в Spring Security?
7. Где хранить JWT и почему это вопрос threat model, а не вкуса?
8. Как проверить transaction rollback в integration test?
9. Почему lazy loading во view/controller — production smell?
10. Как Spring Boot autoconfiguration может создать неожиданный bean?
