---
type: mock
status: active
updated: 2026-07-05
---

# Mock Interview 03 — JVM / Performance / Debug

## Цель

Проверить умение расследовать JVM-проблемы, а не просто перечислять GC.

## Основной блок

1. Из чего состоит JVM memory layout?
2. Heap vs stack vs metaspace vs direct memory.
3. Что такое allocation rate и почему он важен?
4. Чем minor/major/full GC отличаются с точки зрения симптомов?
5. G1: regions, remembered sets, pause target — объясни без пересказа документации.
6. ZGC/Shenandoah: какую проблему решают?
7. Что такое safepoint?
8. Что такое JIT warmup и почему benchmark может врать?
9. Как найти memory leak?
10. Как читать thread dump?
11. Когда JVM flags помогают, а когда вредят?

## Production case

Сервис начал падать по OOMKilled в Kubernetes. JVM логов мало, pod рестартится. Что делаешь?

Ожидаемые направления:

- выяснить container memory limit;
- heap limit vs native/direct/thread/metaspace;
- включить heap dump on OOM;
- GC logs/JFR;
- сравнить RSS и heap usage;
- проверить thread count, direct buffers, Netty, compression, classloading;
- временная стабилизация через limit/requests/replicas/rate limiting.

## Практическое задание

Составь checklist сбора данных до рестарта JVM.

## Связанные заметки

- [[05_JVM_Performance_Debug/Garbage Collection Overview|Garbage Collection Overview]]
- [[05_JVM_Performance_Debug/G1 GC|G1 GC]]
- [[05_JVM_Performance_Debug/ZGC and Shenandoah|ZGC and Shenandoah]]
- [[05_JVM_Performance_Debug/JFR Basics|JFR Basics]]
- [[05_JVM_Performance_Debug/Heap Dump Analysis|Heap Dump Analysis]]
- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]
- [[21_Question_Bank/JVM - вопросы|JVM — вопросы]]
