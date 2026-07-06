---
type: question-bank
status: active
updated: 2026-07-05
---

# JVM Debugging - hard follow-ups

Сложные follow-up вопросы. Используй для mock-интервью и повторения.

## JFR/Profiling

1. Как отличить CPU bottleneck от lock contention по JFR?
2. Что смотреть в JFR при p99 latency spike?
3. Почему heap usage sawtooth сам по себе не проблема?
4. Как понять, что проблема в allocation rate, а не в max heap?
5. Почему высокий GC pause может быть следствием DB latency, а не только JVM?
6. Что даст thread dump, если CPU 100%?
7. Что даст heap dump, если memory leak подозревается, но OOM ещё нет?
8. Какие риски у снятия heap dump в production?
9. Что такое safepoint и почему он может влиять на latency?
10. Почему JIT warmup важен при performance testing?
