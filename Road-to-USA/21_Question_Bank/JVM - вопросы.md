---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — JVM, GC и Performance

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## Memory и allocation

1. Раздели heap, metaspace, code cache, thread stacks и direct/native memory.
2. Как отличить Java heap OOM от native memory exhaustion?
3. Что такое TLAB и как он влияет на allocation throughput?
4. Как escape analysis может устранить allocation или lock?
5. Почему высокая allocation rate не всегда означает memory leak?
6. Как classloader leak удерживает классы и metaspace?
7. Что такое object graph, shallow size и retained size?
8. Как найти dominator в heap dump и почему largest object не всегда root cause?
9. Какие данные собрать до рестарта при подозрении на OOM?
10. Как Native Memory Tracking помогает локализовать native memory growth?

## GC и latency

11. Как throughput, pause time и footprint конфликтуют при выборе GC?
12. Как G1 делит heap на regions и выбирает mixed collections?
13. Что такое remembered sets и card tables?
14. Что означают young GC, mixed GC, concurrent cycle и Full GC в G1?
15. Как allocation failure, promotion pressure и humongous objects влияют на G1?
16. Чем ZGC и Shenandoah отличаются от G1 по целям и механике concurrent relocation?
17. Как читать GC log: allocation rate, pause phases, occupancy, reclaim и safepoint time?
18. Почему увеличение heap может как помочь, так и ухудшить recovery time?
19. Как container memory limit взаимодействует с JVM ergonomics?
20. Как построить эксперимент для сравнения двух GC без benchmark theater?

## JIT, profiling, diagnostics

21. Как interpreter, C1 и C2 участвуют в tiered compilation?
22. Что такое deoptimization и какие assumptions может отменить JVM?
23. Почему microbenchmark без JMH часто врёт?
24. Чем sampling profiler отличается от instrumentation profiler?
25. Как использовать JFR для CPU, allocation, locks, IO и virtual threads?
26. Как отличить high CPU от lock contention по thread dump и профилю?
27. Что такое safepoint и почему time-to-safepoint может быть важнее pause?
28. Как диагностировать «приложение зависло», не начиная с изменения JVM flags?
29. Какие риски remote debugging в production?
30. Составь triage plan для внезапного p99 latency spike.

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
