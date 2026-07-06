---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — Observability и Production

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## Signals и instrumentation

1. Чем monitoring отличается от observability?
2. Какие вопросы отвечают logs, metrics, traces и profiles?
3. Что такое RED, USE и golden signals?
4. Как выбрать SLI, связанный с пользовательским результатом?
5. Чем SLO, SLA и error budget отличаются?
6. Почему высокая cardinality опасна для metrics backend?
7. Как structured logging улучшает поиск и корреляцию?
8. Чем correlation ID, trace ID и span ID отличаются?
9. Как context propagation ломается в async/Kafka pipelines?
10. Что instrumentировать вручную, а что оставить auto-instrumentation?

## OpenTelemetry и alerting

11. Как OpenTelemetry SDK, Collector и backend разделяют ответственность?
12. Какие sampling strategies существуют и что теряется при head sampling?
13. Как tail sampling помогает, и какую цену платит collector?
14. Как span links использовать для messaging?
15. Какие semantic conventions важны для HTTP, DB и messaging?
16. Как связать exemplars metrics с traces?
17. Почему alert на CPU 80% часто плох?
18. Как строить multi-window burn-rate alert?
19. Что должно быть в alert annotation и runbook?
20. Как проверить, что telemetry pipeline не теряет данные при аварии?

## Incident response

21. Что делать в первые 15 минут production incident?
22. Как разделить mitigation и root-cause analysis?
23. Как определить blast radius и customer impact?
24. Какие данные собрать до restart/rollback?
25. Как вести incident timeline и decision log?
26. Как избежать confirmation bias при triage?
27. Как провести blameless postmortem без размывания ответственности?
28. Какие action items считаются сильными?
29. Как диагностировать latency spike через trace → logs → metrics → profile?
30. Как доказать, что исправление устранило root cause, а не симптом?

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
