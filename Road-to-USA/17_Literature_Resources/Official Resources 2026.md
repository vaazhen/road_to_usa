---
type: resources
status: active
updated: 2026-07-05
last_verified: 2026-07-05
---

# Official Resources — проверено 5 июля 2026

Используй эти ссылки как первичный reference. Версии меняются; механизмы и migration notes фиксируй в своих заметках.

## Java / JVM

- JDK 25 project: https://openjdk.org/projects/jdk/25/
- JEPs integrated between JDK 21 and 25: https://openjdk.org/projects/jdk/25/jeps-since-jdk-21
- JDK 26 project: https://openjdk.org/projects/jdk/26/
- Current OpenJDK builds: https://jdk.java.net/
- Java SE 25 API: https://docs.oracle.com/en/java/javase/25/docs/api/
- OpenJDK Developer Guide: https://openjdk.org/guide/
- JDK Mission Control: https://www.oracle.com/java/technologies/jdk-mission-control.html

## Spring

- Spring Boot current reference: https://docs.spring.io/spring-boot/reference/index.html
- Spring Boot system requirements: https://docs.spring.io/spring-boot/system-requirements.html
- Spring Framework reference: https://docs.spring.io/spring-framework/reference/index.html
- Spring Security reference: https://docs.spring.io/spring-security/reference/index.html
- Spring Data JPA reference: https://docs.spring.io/spring-data/jpa/reference/
- Spring AI reference: https://docs.spring.io/spring-ai/reference/index.html
- Spring Boot Actuator: https://docs.spring.io/spring-boot/reference/actuator/index.html

## Data

- PostgreSQL current docs: https://www.postgresql.org/docs/current/index.html
- PostgreSQL performance tips: https://www.postgresql.org/docs/current/performance-tips.html
- Apache Kafka documentation: https://kafka.apache.org/documentation/
- Redis documentation: https://redis.io/docs/latest/
- Elasticsearch current reference: https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html
- OpenSearch documentation: https://docs.opensearch.org/latest/

## Platform

- Docker docs: https://docs.docker.com/
- Kubernetes docs: https://kubernetes.io/docs/home/
- Helm docs: https://helm.sh/docs/
- Testcontainers for Java: https://java.testcontainers.org/

## Observability

- OpenTelemetry docs: https://opentelemetry.io/docs/
- OpenTelemetry Java: https://opentelemetry.io/docs/languages/java/
- OpenTelemetry semantic conventions: https://opentelemetry.io/docs/specs/semconv/
- Prometheus docs: https://prometheus.io/docs/introduction/overview/
- Grafana docs: https://grafana.com/docs/
- Google SRE books: https://sre.google/books/

## Architecture and protocols

- RFC index: https://www.rfc-editor.org/
- gRPC docs: https://grpc.io/docs/
- OAuth 2.0 Security Best Current Practice: https://datatracker.ietf.org/doc/html/rfc9700
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/

## AI Engineering

- OpenAI developer docs: https://developers.openai.com/
- Anthropic docs: https://docs.anthropic.com/
- Google Gemini API docs: https://ai.google.dev/gemini-api/docs
- Model Context Protocol: https://modelcontextprotocol.io/docs/getting-started/intro
- OWASP Top 10 for LLM Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- NIST AI RMF: https://www.nist.gov/itl/ai-risk-management-framework

## Learning methodology

- Review of spacing and retrieval practice: https://www.nature.com/articles/s44159-022-00089-1
- Make It Stick — Brown, Roediger, McDaniel.
- The Cambridge Handbook of Cognition and Education — Dunlosky and Rawson.

## Update protocol

Раз в квартал:

1. проверь JDK GA/LTS и supported Spring Boot lines;
2. проверь breaking changes в Kafka/Kubernetes/OpenTelemetry;
3. обнови только заметки, где изменились API, defaults или operational guidance;
4. поставь `last_verified`;
5. запусти link audit.
