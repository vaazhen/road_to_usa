---
type: roadmap
status: active
updated: 2026-07-05
---

# Senior Java Interview Roadmap — 16 недель

Цель: подготовиться не к «вопросам по Java», а к реальному Senior Java Backend interview loop: Java Core, Concurrency, JVM, Spring, базы данных, Kafka/Redis, system design, production debugging, leadership и trade-offs.

## Принцип прохождения

Каждая неделя закрывается не чтением, а доказательством:

- 1–2 темы объяснены вслух без заметок;
- решены кодовые задачи или production-кейсы;
- пройден один mock interview;
- слабые зоны занесены в [[24_Dashboards/Interview Scoreboard|Interview Scoreboard]];
- обновлён weekly review.

## Фаза 1 — фундамент Java и мышление через контракты

### Неделя 1 — Java Core, Object contract, Collections

Главные темы:

- [[03_Java_Core/Java Core Master Map|Java Core Master Map]]
- [[03_Java_Core/Object equals hashCode toString|Object contracts]]
- [[03_Java_Core/HashMap Deep Dive|HashMap Deep Dive]]
- [[03_Java_Core/Collections Framework Deep Dive|Collections Framework Deep Dive]]
- [[03_Java_Core/Date Time API Time Zones Clock|Date Time API / Clock]]
- [[03_Java_Core/Enum EnumSet EnumMap|Enum / EnumSet / EnumMap]]
- [[03_Java_Core/ArrayList LinkedList ArrayDeque|ArrayList / LinkedList / ArrayDeque]]
- [[03_Java_Core/Sets TreeMap Comparator|Sets / TreeMap / Comparator]]
- [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]]
- [[03_Java_Core/Immutability Defensive Copy String|Immutability / String]]
- [[21_Question_Bank/Java Core - вопросы|Java Core — основной банк]]
- [[21_Question_Bank/Java Core - hard follow-ups|Java Core — hard follow-ups]]

Что должен уметь:

- объяснить контракт `equals/hashCode` через Map/Set и воспроизвести mutable-key bug;
- пройти `HashMap.put/get/resize`, выбрать collection по workload и объяснить comparator contract;
- объяснить type erasure и ограничения generics;
- показать, где records/sealed улучшают доменную модель;
- отличить API-удобство от production-безопасности.

Проверка: [[16_Mock_Interviews/Mock Interview 01 — Java Core Collections Generics|Mock 01 — Java Core / Collections / Generics]].

### Неделя 2 — Functional style, IO/NIO, Reflection

Главные темы:

- [[03_Java_Core/Functional Interfaces Predicate Consumer Supplier Function|Functional Interfaces]]
- [[03_Java_Core/IO NIO|IO NIO]]
- [[03_Java_Core/Reflection|Reflection]]
- [[03_Java_Core/Java 21 to Java 25|Java 21 to Java 25]]

Что должен уметь:

- объяснить functional interfaces без пересказа названий;
- показать, где reflection опасен для производительности, безопасности и AOT;
- объяснить NIO через buffers/channels/selectors;
- связать современные Java features с Spring/backend-кодом.

## Фаза 2 — Concurrency и JVM

### Неделя 3 — Threads, JMM, happens-before

Главные темы:

- [[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]
- [[04_Concurrency/Java Memory Model|Java Memory Model]]
- [[04_Concurrency/happens-before|happens-before]]
- [[04_Concurrency/synchronized & volatile|synchronized & volatile]]
- [[21_Question_Bank/Concurrency - вопросы|Concurrency — вопросы]]

Что должен уметь:

- объяснить visibility, atomicity, ordering;
- разобрать happens-before на коде;
- отличить `volatile`, monitor lock, atomic classes и immutable design;
- найти race condition в простом сервисе.

Проверка: [[16_Mock_Interviews/Mock Interview 02 — Concurrency JMM|Mock 02 — Concurrency / JMM]].

### Неделя 4 — Executors, CompletableFuture, Virtual Threads

Главные темы:

- [[04_Concurrency/ExecutorService|ExecutorService]]
- [[04_Concurrency/CompletableFuture|CompletableFuture]]
- [[04_Concurrency/Virtual Threads|Virtual Threads]]
- [[04_Concurrency/ConcurrentHashMap Internals|ConcurrentHashMap Internals]]
- [[04_Concurrency/Deadlock, Livelock, Starvation|Deadlock, Livelock, Starvation]]

Что должен уметь:

- выбрать executor под workload;
- объяснить thread starvation и backpressure;
- оценить, когда virtual threads помогают, а когда не решают проблему;
- провести разбор deadlock по thread dump.

### Неделя 5 — JVM memory, GC, profiling

Главные темы:

- [[05_JVM_Performance_Debug/JVM Performance Master Map|JVM Performance Master Map]]
- [[05_JVM_Performance_Debug/JVM Memory Model|JVM Memory Model]]
- [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]
- [[05_JVM_Performance_Debug/G1 GC|G1 GC]]
- [[05_JVM_Performance_Debug/ZGC and Shenandoah|ZGC and Shenandoah]]
- [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]

Что должен уметь:

- объяснить heap/non-heap/metaspace/thread stacks;
- читать GC симптомы: allocation rate, pause time, promotion, fragmentation;
- выбрать первые действия при latency spike;
- отличить CPU-bound, IO-bound, lock contention, memory leak.

Проверка: [[16_Mock_Interviews/Mock Interview 03 — JVM Performance Debug|Mock 03 — JVM / Performance / Debug]].

### Неделя 6 — Debugging: heap dump, thread dump, JIT, classloader

Главные темы:

- [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]
- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]
- [[05_JVM_Performance_Debug/JIT C1 C2|JIT C1 C2]]
- [[05_JVM_Performance_Debug/ClassLoader|ClassLoader]]
- [[05_JVM_Performance_Debug/JVM Tuning Flags|JVM Tuning Flags]]

Что должен уметь:

- построить production-debugging plan;
- объяснить, какие данные собирать до рестарта;
- не лечить JVM флагами без гипотезы;
- аргументировать tuning через метрики.

## Фаза 3 — Spring Enterprise

### Неделя 7 — Spring Core, beans, autoconfiguration, AOP

Главные темы:

- [[06_Spring_Enterprise/Spring Boot Enterprise Master Map|Spring Boot Enterprise Master Map]]
- [[06_Spring_Enterprise/Spring Bean Lifecycle|Spring Bean Lifecycle]]
- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]
- [[06_Spring_Enterprise/Spring AOP|Spring AOP]]
- [[21_Question_Bank/Spring - вопросы|Spring — вопросы]]

Что должен уметь:

- объяснить bean lifecycle без «магии Spring»;
- разобрать autoconfiguration через conditions;
- объяснить proxy-based AOP и self-invocation;
- связать AOP с transactions/security/observability.

### Неделя 8 — Transactions, propagation, Hibernate N+1

Главные темы:

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]
- [[06_Spring_Enterprise/Transaction Propagation|Transaction Propagation]]
- [[06_Spring_Enterprise/Hibernate N+1 Problem|Hibernate N+1 Problem]]
- [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]]
- [[06_Spring_Enterprise/Testcontainers|Testcontainers]]

Что должен уметь:

- объяснить границы транзакций в сервисном слое;
- разобрать propagation на production-примерах;
- найти N+1 и предложить fix;
- отделить unit/integration/contract tests.

Проверка: [[16_Mock_Interviews/Mock Interview 04 — Spring Transactions Security|Mock 04 — Spring / Transactions / Security]].

### Неделя 9 — Security, WebFlux, production Spring

Главные темы:

- [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]]
- [[06_Spring_Enterprise/WebFlux Reactor|WebFlux Reactor]]
- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Playbook]]

Что должен уметь:

- объяснить OAuth2/OIDC на уровне flow и threat model;
- понимать JWT pitfalls: expiration, revocation, key rotation, scopes;
- отличить servlet stack от reactive stack;
- объяснить backpressure и blocking call внутри reactive pipeline.

## Фаза 4 — Data layer и интеграции

### Неделя 10 — PostgreSQL, indexes, isolation, locks

Главные темы:

- [[07_Databases/Database Master Map|Database Master Map]]
- [[07_Databases/PostgreSQL Indexes|PostgreSQL Indexes]]
- [[07_Databases/Transaction Isolation|Transaction Isolation]]
- [[07_Databases/MVCC|MVCC]]
- [[07_Databases/Locks and Deadlocks in DB|Locks and Deadlocks in DB]]
- [[07_Databases/EXPLAIN ANALYZE|EXPLAIN ANALYZE]]
- [[21_Question_Bank/Databases - вопросы|Databases — вопросы]]

Что должен уметь:

- читать query plan;
- объяснить btree/partial/composite indexes;
- отличить dirty/non-repeatable/phantom/read skew/write skew;
- расследовать deadlock/lock wait/slow query.

Проверка: [[16_Mock_Interviews/Mock Interview 05 — DB PostgreSQL Hibernate|Mock 05 — DB / PostgreSQL / Hibernate]].

### Неделя 11 — Replication, partitioning, migrations, NoSQL

Главные темы:

- [[07_Databases/Replication|Replication]]
- [[07_Databases/Partitioning|Partitioning]]
- [[07_Databases/Flyway Liquibase|Flyway Liquibase]]
- [[07_Databases/MongoDB Basics|MongoDB Basics]]
- [[07_Databases/Elasticsearch OpenSearch|Elasticsearch OpenSearch]]

Что должен уметь:

- объяснить read replicas, lag, consistency trade-offs;
- выбрать partition key;
- построить безопасный migration plan;
- не выбирать NoSQL без причины.

### Неделя 12 — Kafka, Redis, Outbox, Saga

Главные темы:

- [[08_Integration_Kafka_Redis/Kafka Master Map|Kafka Master Map]]
- [[08_Integration_Kafka_Redis/Kafka Delivery Semantics|Kafka Delivery Semantics]]
- [[08_Integration_Kafka_Redis/Kafka Idempotency|Kafka Idempotency]]
- [[08_Integration_Kafka_Redis/Kafka Offsets|Kafka Offsets]]
- [[08_Integration_Kafka_Redis/Outbox Pattern|Outbox Pattern]]
- [[08_Integration_Kafka_Redis/Saga Pattern|Saga Pattern]]
- [[08_Integration_Kafka_Redis/Redis Caching Patterns|Redis Caching Patterns]]

Что должен уметь:

- объяснить at-most/at-least/exactly-once на практике;
- проектировать idempotent consumer;
- объяснить offset commit strategy;
- выбрать cache-aside/write-through/read-through;
- не ломать consistency в distributed transactions.

Проверка: [[16_Mock_Interviews/Mock Interview 06 — Kafka Redis Integration|Mock 06 — Kafka / Redis / Integration]].

## Фаза 5 — Architecture, System Design, DevOps

### Неделя 13 — API, rate limiter, notification/payment/messenger

Главные темы:

- [[09_System_Design/System Design Master Map|System Design Master Map]]
- [[09_System_Design/API Design|API Design]]
- [[09_System_Design/Rate Limiter Design|Rate Limiter Design]]
- [[09_System_Design/Payment System Design|Payment System Design]]
- [[09_System_Design/Notification System Design|Notification System Design]]
- [[09_System_Design/Messenger System Design|Messenger System Design]]

Что должен уметь:

- начинать дизайн с требований и ограничений;
- считать capacity хотя бы грубо;
- выбирать storage/messaging/cache под требования;
- обсуждать consistency, availability, latency, operability.

Проверка: [[16_Mock_Interviews/Mock Interview 07 — System Design Backend|Mock 07 — System Design]].

### Неделя 14 — DDD, CQRS, Event Sourcing, Hexagonal

Главные темы:

- [[10_Architecture/Architecture Master Map|Architecture Master Map]]
- [[10_Architecture/DDD|DDD]]
- [[10_Architecture/Bounded Context|Bounded Context]]
- [[10_Architecture/Clean Architecture|Clean Architecture]]
- [[10_Architecture/Hexagonal Architecture|Hexagonal Architecture]]
- [[10_Architecture/CQRS|CQRS]]
- [[10_Architecture/Event Sourcing|Event Sourcing]]
- [[10_Architecture/Microservices vs Modular Monolith|Microservices vs Modular Monolith]]

Что должен уметь:

- не путать DDD с entity/repository;
- объяснить bounded context через язык и ownership;
- аргументировать modular monolith vs microservices;
- понимать operational cost архитектурных решений.

### Неделя 15 — Docker, Kubernetes, Observability

Главные темы:

- [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Basics]]
- [[11_Docker_Kubernetes_DevOps/Kubernetes Master Map|Kubernetes Basics]]
- [[11_Docker_Kubernetes_DevOps/Helm Basics|Helm Basics]]
- [[12_Observability_Production/Prometheus Grafana|Prometheus Grafana]]
- [[12_Observability_Production/SLI SLO SLA|SLI SLO SLA]]
- [[12_Observability_Production/Structured Logging|Structured Logging]]

Что должен уметь:

- объяснить readiness/liveness/startup probes;
- читать симптомы через metrics/logs/traces;
- строить alert не по шуму, а по пользовательскому влиянию;
- провести incident review.

Проверка: [[16_Mock_Interviews/Mock Interview 08 — Production Incident|Mock 08 — Production Incident]].

## Фаза 6 — финальная сборка перед собеседованиями

### Неделя 16 — Mixed senior loop

Задачи:

- пройти 3 mixed mock interview;
- закрыть все `weak` темы из scoreboard;
- подготовить 5 production stories по STAR/technical narrative;
- повторить hard follow-ups из [[21_Question_Bank/Concurrency - hard follow-ups|Concurrency hard follow-ups]], [[21_Question_Bank/System Design - hard follow-ups|System Design hard follow-ups]], [[21_Question_Bank/Spring Enterprise - hard follow-ups|Spring Enterprise hard follow-ups]].

Финальная проверка:

- [[16_Mock_Interviews/Mock Interview 09 — Leadership Behavioral|Mock 09 — Leadership / Behavioral]]
## Минимальный Definition of Done по теме

Тема считается закрытой, когда ты можешь:

1. объяснить её за 90 секунд;
2. ответить на 5 follow-up вопросов;
3. привести production incident или архитектурный trade-off;
4. показать кодовый пример или схему;
5. назвать метрику/лог/тест, который доказывает корректность.
