---
type: mock
status: active
updated: 2026-07-05
---

# Mock Interview 04 — Spring / Transactions / Security

## Цель

Проверить Spring как production framework: lifecycle, proxy, transactions, security, testing.

## Основной блок

1. Как создаётся Spring bean от scanning до initialization?
2. Что такое BeanPostProcessor и где он используется?
3. Как работает Spring Boot autoconfiguration?
4. Почему `@Transactional` может не сработать?
5. Proxy-based AOP: JDK proxy vs CGLIB.
6. Self-invocation problem: пример и решения.
7. Propagation: REQUIRED, REQUIRES_NEW, NESTED — практические различия.
8. Isolation level в Spring и в базе: почему это не одно и то же?
9. Hibernate N+1: как найти и как исправить?
10. JWT/OAuth2/OIDC: объясни flow и зоны риска.
11. Как тестировать Spring-сервис: unit vs slice vs integration vs Testcontainers?

## Production case

В сервисе списания денег транзакция помечена `@Transactional`, но иногда появляется двойное списание. Как расследуешь?

Ожидаемые направления:

- идемпотентность операции;
- уникальные constraints;
- isolation/locking;
- retries;
- outbox/event duplication;
- proxy/self-invocation;
- границы транзакции;
- external call внутри transaction;
- audit trail.

## Связанные заметки

- [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]]
- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]
- [[06_Spring_Enterprise/Spring AOP|Spring AOP]]
- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]
- [[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]]
- [[06_Spring_Enterprise/Hibernate N+1 Problem|Hibernate N+1 Problem]]
- [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]]
- [[21_Question_Bank/Spring - вопросы|Spring — вопросы]]
