---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — Docker, Kubernetes и Platform

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## Containers

1. Чем image, container, layer и registry отличаются?
2. Как multi-stage build уменьшает attack surface и размер image?
3. Почему запуск от root опасен и как настроить non-root image?
4. Как выбрать base image и проверить CVE/SBOM?
5. Как JVM видит cgroup CPU/memory limits?
6. Почему `latest` tag опасен?
7. Как graceful shutdown работает при SIGTERM?
8. Что хранить в image, env, ConfigMap, Secret и external secret store?
9. Как Docker networking и DNS связывают сервисы?
10. Как диагностировать контейнер, который локально работает, а в cluster нет?

## Kubernetes

11. Чем Pod, ReplicaSet, Deployment, StatefulSet и DaemonSet отличаются?
12. Как Service выбирает Pods и какую роль играют endpoints?
13. Чем Ingress отличается от Gateway API и Service LoadBalancer?
14. Как readiness, liveness и startup probes должны различаться?
15. Почему неправильная liveness probe усиливает аварию?
16. Как requests и limits влияют на scheduling, QoS, throttling и OOMKill?
17. Как HPA принимает решение и почему CPU metric может быть недостаточна?
18. Как rolling update параметры влияют на capacity?
19. Как PDB, topology spread и anti-affinity улучшают availability?
20. Как RBAC и service accounts ограничивают blast radius?
21. Как расследовать CrashLoopBackOff, Pending и OOMKilled?
22. Как проверить DNS, network policy и TLS внутри cluster?

## Delivery и operations

23. Как CI отличается от continuous delivery и continuous deployment?
24. Что проверять до production: tests, scan, provenance, migration, rollback?
25. Чем blue-green, canary и rolling deployment отличаются?
26. Как Helm values и templates могут создавать configuration drift?
27. Как GitOps меняет deployment workflow?
28. Что должно входить в runbook сервиса?
29. Как проводить rollback, если schema уже несовместима?
30. Какие platform abstractions помогают командам, а какие скрывают критичные детали?
31. Как определить SLO самой платформы?
32. Составь triage для сервиса: p99 растёт только в Kubernetes.

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
