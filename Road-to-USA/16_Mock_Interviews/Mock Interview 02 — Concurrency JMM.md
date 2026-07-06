---
type: mock
status: active
updated: 2026-07-05
---

# Mock Interview 02 — Concurrency / JMM

## Цель

Проверить, видишь ли ты concurrency не как набор классов, а как модель памяти, синхронизацию, liveness и production-debugging.

## Основной блок

1. Объясни разницу между concurrency и parallelism.
2. Что такое Java Memory Model и зачем она нужна?
3. Visibility, atomicity, ordering — различия и примеры.
4. Что гарантирует `volatile`? Что не гарантирует?
5. Что даёт `synchronized` кроме mutual exclusion?
6. Объясни happens-before на примере publish/consume.
7. Почему double-checked locking раньше был сломан и как его делать сейчас?
8. Чем `AtomicInteger` отличается от `LongAdder`?
9. Как `ConcurrentHashMap` решает проблему конкурентного доступа?
10. Что такое deadlock, livelock, starvation? Как диагностировать?
11. Как выбрать размер thread pool?
12. Virtual Threads: что они решают, а что нет?

## Production case

После релиза p99 latency вырос с 200 ms до 4 s. CPU нормальный, memory нормальная, но thread pool забит. Какой план диагностики?

Ожидаемые направления:

- thread dump;
- blocking calls;
- pool saturation;
- lock contention;
- downstream latency;
- queue size;
- timeout policy;
- bulkhead/backpressure.

## Coding drill

Найди race condition в lazy cache initialization и предложи 2 корректных варианта: через `synchronized` и через `ConcurrentHashMap.computeIfAbsent`.

## Связанные заметки

- [[04_Concurrency/Java Memory Model|Java Memory Model]]
- [[04_Concurrency/happens-before|happens-before]]
- [[04_Concurrency/synchronized & volatile|synchronized & volatile]]
- [[04_Concurrency/ExecutorService|ExecutorService]]
- [[04_Concurrency/Virtual Threads|Virtual Threads]]
- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]
- [[21_Question_Bank/Concurrency - вопросы|Concurrency — вопросы]]
