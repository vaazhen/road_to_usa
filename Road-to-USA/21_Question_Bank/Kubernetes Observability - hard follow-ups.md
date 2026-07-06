---
type: question-bank
status: active
updated: 2026-07-05
---

# Kubernetes Observability - hard follow-ups

Сложные follow-up вопросы. Используй для mock-интервью и повторения.

## K8s/OTel

1. Чем readiness probe отличается от liveness probe в реальном incident?
2. Почему неправильная liveness probe может усилить аварию?
3. Как найти причину CrashLoopBackOff?
4. Что проверять при OOMKilled?
5. Как отличить проблему приложения от проблемы ingress/network?
6. Как correlationId связан с traceId?
7. Почему logs без structured fields плохо работают в incident?
8. Какой SLI выбрать для backend API?
9. Почему alert на CPU > 80% может быть плохим alert?
10. Как через trace найти медленный downstream?
