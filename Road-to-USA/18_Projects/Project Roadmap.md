---
type: projects
status: active
updated: 2026-07-05
---

# Project Roadmap

## Зачем нужны проекты

Проект — доказательство нескольких Senior-компетенций в одной системе. Он должен создавать material для интервью: architecture decisions, incidents, measurements, migrations и trade-offs.

## Project 1 — Order / Payment Platform

### Стек

Java 25 baseline, Spring Boot, PostgreSQL, Kafka, Redis, Outbox, Testcontainers, Docker Compose, OpenTelemetry, Prometheus/Grafana.

### Обязательные сценарии

- idempotent create payment;
- optimistic/pessimistic concurrency case;
- transactional outbox;
- duplicate event handling;
- cache invalidation;
- schema migration expand/contract;
- graceful shutdown;
- tracing HTTP → DB → Kafka.

### Evidence

- ADR: modular monolith vs services;
- load test и capacity estimate;
- incident: pool exhaustion или consumer lag;
- dashboard и SLO;
- runbook и rollback.

## Project 2 — Observability and Incident Lab

Три Spring-сервиса + PostgreSQL + Kafka + OpenTelemetry Collector + Prometheus + Grafana + Tempo/Jaeger + Loki.

Инъекции отказов:

- slow downstream;
- DB lock;
- memory growth;
- thread pool saturation;
- bad retry policy;
- dropped trace context.

Результат: для каждого инцидента symptom, hypothesis tree, telemetry, mitigation, root cause и prevention.

## Project 3 — Java Knowledge Assistant

Spring AI или LangChain4j + PostgreSQL/pgvector или специализированная vector DB + ingestion + hybrid retrieval + evaluation + observability.

Обязательные части:

- permission-aware retrieval;
- versioned prompts/schemas;
- eval dataset;
- groundedness/retrieval metrics;
- tool authorization;
- prompt injection tests;
- latency/cost budgets;
- fallback и rollback.

## Общий Definition of Done

- [ ] README запускает проект с нуля.
- [ ] Архитектура нарисована и объяснена.
- [ ] Есть минимум 5 ADR.
- [ ] Tests покрывают critical paths.
- [ ] Есть load test и baseline metrics.
- [ ] Есть dashboards, alerts и runbook.
- [ ] Проведён failure injection.
- [ ] Есть безопасная migration и rollback strategy.
- [ ] Подготовлен 5-минутный рассказ для интервью.

## Правило объёма

Один законченный проект с измерениями и incident stories ценнее трёх skeleton repositories. Начинай следующий только после создания evidence package по текущему.
