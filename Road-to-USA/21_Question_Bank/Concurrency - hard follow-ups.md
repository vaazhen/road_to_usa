---
type: question-bank
status: active
updated: 2026-07-05
---

# Concurrency - hard follow-ups

Сложные follow-up вопросы. Используй для mock-интервью и повторения.

## Java Memory Model

1. Почему `volatile` не делает compound operation атомарной?
2. Что конкретно означает happens-before и почему это не то же самое, что порядок строк в коде?
3. Почему double-checked locking был сломан до Java 5 без volatile?
4. Как final fields связаны с safe publication?
5. Когда `synchronized` может быть быстрее, чем самодельный lock-free код?
6. Почему тест на многопоточность может проходить 1000 раз и всё равно быть неправильным?
7. Как объяснить visibility problem через CPU cache/store buffer без ухода в железо слишком глубоко?
8. Что будет, если опубликовать mutable object без happens-before?
9. Как virtual threads меняют модель конкурентности, но не отменяют JMM?
10. Почему `AtomicReference` не решает ABA problem без дополнительных техник?

## Executors

1. Почему `Executors.newFixedThreadPool` может быть опасен из-за unbounded queue?
2. Что будет, если blocking task положить в общий ForkJoinPool?
3. Как выбрать размер thread pool для CPU-bound и IO-bound задач?
4. Почему `CompletableFuture.supplyAsync` без executor может быть production smell?
5. Как корректно остановить ExecutorService?
