---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — Concurrency и JMM

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## JMM и синхронизация

1. Раздели visibility, atomicity и ordering на одном примере race condition.
2. Какие happens-before отношения заданы JMM и как ими доказать корректность кода?
3. Что гарантирует `volatile`, а чего не гарантирует?
4. Почему double-checked locking стал корректным только с `volatile`?
5. Как monitor enter/exit связан с memory visibility?
6. Что такое safe publication и какими способами её обеспечить?
7. Почему `final` поля имеют специальные гарантии публикации?
8. Как false sharing проявляется в метриках и как его уменьшать?
9. Когда atomics лучше locks, а когда CAS-loop становится проблемой?
10. Чем `LongAdder` отличается от `AtomicLong` по точности чтения и contention?

## Executors и async

11. Как выбрать размер пула для CPU-bound и IO-bound workload? Какие допущения нужны?
12. Что происходит при переполнении очереди `ThreadPoolExecutor` и как выбрать rejection policy?
13. Почему unbounded queue может скрыть перегрузку до OOM?
14. Как корректно завершить `ExecutorService` и обработать незавершённые задачи?
15. Чем `Future` cancellation отличается от гарантированной остановки задачи?
16. Как exception propagation работает в `CompletableFuture`?
17. Чем `thenApply`, `thenCompose`, `handle`, `exceptionally` и `whenComplete` отличаются?
18. Какие риски использования common ForkJoinPool в server application?
19. Что такое work stealing и для какого типа задач он полезен?
20. Как сохранить MDC/security context при async execution?

## Locks, deadlocks, virtual threads

21. Чем `synchronized`, `ReentrantLock`, `ReadWriteLock` и `StampedLock` отличаются?
22. Когда condition variables нужны вместо busy waiting?
23. Как доказать наличие deadlock по thread dump?
24. Чем deadlock, livelock и starvation отличаются по симптомам?
25. Какие четыре условия Coffman нужны для deadlock и как нарушить каждое?
26. Что такое pinning virtual thread и как найти его в JFR?
27. Почему virtual threads не увеличивают DB connection pool и внешние rate limits?
28. Когда structured concurrency улучшает управление жизненным циклом задач?
29. Как backpressure связан с concurrency limits и bulkhead?
30. Спроектируй idempotent concurrent обработчик, который переживает повторный запуск.

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
