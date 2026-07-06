---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — Tooling и Debugging

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## IntelliJ и debugger

1. Когда breakpoint меняет timing и скрывает race condition?
2. Чем line, method, exception, field watchpoint и conditional breakpoint отличаются?
3. Как использовать evaluate expression безопасно и не вызвать side effects?
4. Как читать frames, variables и thread states?
5. Когда suspend all threads полезен, а когда опасен?
6. Как debug-ить forked tests Maven Surefire/Failsafe?
7. Почему breakpoint в Gradle/Maven plugin не срабатывает без attach?
8. Как remote debug подключается через JDWP и какие security risks?
9. Как debug-ить classpath/dependency conflict?
10. Как использовать IntelliJ HTTP Client для воспроизводимого API scenario?

## Build tools и diagnostics

11. Как Maven lifecycle, phases, goals и plugins связаны?
12. Как Gradle configuration phase отличается от execution phase?
13. Что делает Gradle daemon и configuration cache?
14. Как dependency mediation работает в Maven и Gradle?
15. Как найти, кто притянул конфликтующую dependency?
16. Как воспроизвести CI-only failure локально?
17. Как разделить JVM build tool, test JVM и application JVM?
18. Как собирать thread dump, heap dump и JFR без IDE?
19. Когда использовать `jcmd`, `jstack`, `jmap`, `jfr`, async-profiler?
20. Как написать минимальный reproducible example для bug report?

## Engineering workflow

21. Как использовать AI coding assistant без потери понимания и review quality?
22. Какие изменения нельзя принимать без теста или документации?
23. Как проводить dependency upgrade с compatibility matrix и rollback?
24. Как отделить IDE issue от build-system issue?
25. Как настроить reproducible builds?
26. Какие артефакты приложить к production debugging handoff?
27. Как проверить generated code и annotation processors?
28. Как найти источник медленной сборки?
29. Как выбирать между debugger, logs, tests и profiler?
30. Как не утечь secrets через debug output и HTTP client files?

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
