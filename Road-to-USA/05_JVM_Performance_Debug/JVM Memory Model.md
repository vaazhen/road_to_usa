---
type: skill
area: JVM
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - jvm
related:
---

# Java Memory Model — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: не “прочитать и забыть”, а научиться самому объяснять JMM, отвечать на follow-up и применять тему в production/debugging.

---

## TL;DR

JMM определяет, какие значения один поток имеет право увидеть после записи другим потоком, и какие гарантии порядка/видимости даёт синхронизация. Главный фокус: `happens-before`, `volatile`, `synchronized`, safe publication, `final` fields, атомарность и переупорядочивание.

---

## Mental model

Представь, что каждый поток ведёт свой “рабочий черновик” значений и не обязан немедленно показывать изменения другим потокам. `volatile`, `synchronized`, `Lock`, `Thread.start/join`, безопасная публикация через `final` — это не “магическое обновление всего мира”, а правила, по которым JVM обязана сделать часть изменений видимой и упорядоченной.

Где метафора ломается: в реальности нет обязательного физического “черновика” у каждого потока. JMM описывает не железо напрямую, а допустимое поведение программы при оптимизациях JIT, CPU, кэшей и компилятора.

---

## Как это работает внутри

### 1. JMM — это не heap/stack

JMM не отвечает “где лежит объект: heap или stack”. Она отвечает: **какое значение read-операция может увидеть**, если write-операция произошла в другом потоке.

### 2. Без синхронизации JVM имеет свободу оптимизации

Если между потоками нет `happens-before`, JVM/JIT/CPU могут:

- переупорядочивать операции;

- кэшировать значения;

- выносить чтение из цикла;

- не перечитывать обычное поле;

- делать код корректным в single-thread, но неожиданным в multi-thread.

### 3. `happens-before` — центральное понятие

Если действие A `happens-before` действие B, то результаты A должны быть видимы B.

Основные источники:

- запись в `volatile` поле → последующее чтение этого же `volatile` поля;

- `unlock` монитора → последующий `lock` того же монитора;

- `Thread.start()` → действия внутри запущенного потока;

- действия потока → успешный `Thread.join()` в другом потоке;

- запись `final` полей в конструкторе → чтение этих полей после безопасной публикации объекта;

- transitive closure: если A hb B и B hb C, значит A hb C.

### 4. Visibility, ordering, atomicity — разные вещи

- **Visibility** — увидит ли другой поток изменение.

- **Ordering** — в каком порядке операции можно наблюдать.

- **Atomicity** — может ли операция быть разорвана на части.

`volatile` даёт visibility и ordering, но не делает `counter++` атомарным.

`synchronized` даёт visibility + ordering + mutual exclusion.

### 5. `volatile`

`volatile` полезен для:

- stop/shutdown flags;

- publication of immutable/config-like object reference;

- simple state flag;

- double-checked locking при корректной реализации.

`volatile` плох для:

- составных операций (`++`, check-then-act);

- инвариантов из нескольких полей;

- сложных state machines;

- случаев, где нужна взаимная блокировка.

### 6. `synchronized`

`synchronized` работает через монитор объекта:

- вход в блок = lock/monitor enter;

- выход из блока = unlock/monitor exit;

- unlock одного потока `happens-before` последующий lock другого потока на том же мониторе.

Плюс: проще доказать корректность.

Минус: может давать contention, blocked threads, latency spikes.

### 7. `final` fields и safe publication

`final` поля получают специальные гарантии видимости после конструктора, но только если объект не “утёк” из конструктора (`this escape`). Если ссылка на объект стала доступна другим потокам до завершения конструктора — гарантия ломается.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Дай определение JMM.

2. Объясни, что она решает проблему видимости и порядка операций между потоками.

3. Назови `happens-before` как центральный механизм.

4. Укажи источники гарантий: `volatile`, `synchronized`, `Lock`, `start/join`, `final` fields.

5. Покажи, где ломается: non-volatile stop flag, `counter++`, broken DCL, unsafe publication.

6. Назови trade-off: сильнее гарантия → проще корректность, но выше цена по contention/latency.

7. Скажи, когда НЕ лезть в ручную синхронизацию: immutable design, concurrent collections, queues, actors/message passing, DB transaction.

---

## Production case

Сценарий для самостоятельного разбора:

> После релиза сервис иногда не завершает graceful shutdown. Kubernetes отправляет SIGTERM, Spring начинает shutdown, но один worker продолжает висеть. Через `terminationGracePeriodSeconds` pod убивается через SIGKILL. Локально баг не воспроизводится.

Разбери сам:

1. Какие 5 гипотез?

2. Какие логи нужны?

3. Какие метрики смотреть?

4. Какой thread dump снять?

5. Что искать в thread dump?

6. Как проверить, что это именно visibility bug?

7. Какой минимальный fix?

8. Какие regression tests написать?

9. Какой code review rule добавить?

10. Как это объяснить на postmortem?

Ожидаемый уровень Senior: не просто сказать “добавить volatile”, а показать путь: symptom → evidence → root cause → fix → prevention.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **JMM не равна “heap/stack”**

   Middle часто объясняет память физически. Senior объясняет правила допустимых наблюдений между потоками.

2. **Visibility ≠ atomicity ≠ ordering**

   `volatile` решает не всё. `counter++`, `check-then-act`, несколько связанных полей — не становятся безопасными.

3. **Safe publication**

   Объект может быть опубликован некорректно. Проблема не только в изменяемости после создания, но и в моменте передачи ссылки другим потокам.

4. **`final` fields имеют специальную семантику**

   Но она ломается при `this escape`.

5. **Debug/logging может маскировать баг**

   Breakpoints, logging, IO, timing и JIT-деоптимизация могут менять поведение concurrency-багов.

6. **`sleep()` и `yield()` не синхронизируют память**

   Они не создают `happens-before`.

---

## Типичные ошибки и антипаттерны

### 1. Stop flag без `volatile`

```java

public class Worker {

    private boolean running = true;



    public void stop() {

        running = false;

    }



    public void run() {

        while (running) {

            // work

        }

    }

}

```

Почему ломается:

- чтение `running` может быть закэшировано;

- JIT может вынести чтение из цикла;

- другой поток изменит значение, но worker его не увидит.

Что проверить:

- поведение в Run vs Debug;

- исчезает ли баг при логировании;

- thread dump показывает поток в `RUNNABLE`.

---

### 2. `volatile counter++`

```java

public class Counter {

    private volatile int value = 0;



    public void increment() {

        value++;

    }



    public int get() {

        return value;

    }

}

```

Почему ломается:

- `value++` = read → add → write;

- два потока могут прочитать одно и то же значение;

- `volatile` делает чтение/запись видимыми, но не делает всю последовательность атомарной.

---

### 3. Broken double-checked locking

```java

public class Singleton {

    private static Singleton instance;



    public static Singleton getInstance() {

        if (instance == null) {

            synchronized (Singleton.class) {

                if (instance == null) {

                    instance = new Singleton();

                }

            }

        }

        return instance;

    }

}

```

Почему ломается:

- ссылка может стать видимой до полной инициализации объекта;

- без `volatile` нет нужных ordering/visibility guarantees.

---

### 4. `this escape` из конструктора

```java

import java.util.ArrayList;

import java.util.List;



public class Registry {

    static final List<Object> OBJECTS = new ArrayList<>();

}



class UserService {

    private final String url;



    UserService() {

        Registry.OBJECTS.add(this); // this escape

        this.url = "jdbc:postgresql://localhost/db";

    }

}

```

Почему ломается:

- другой поток может получить ссылку на объект до завершения конструктора;

- `final` semantics уже не гарантирует корректную публикацию.

---

## Практика руками

### Задача 1 — visibility bug

Сделай:

1. Worker с `boolean running`.

2. Поток крутится в `while (running)`.

3. Второй поток через 1 секунду вызывает `stop()`.

4. Запусти много раз.

5. Повтори с `volatile`.

Результат:

- код;

- вывод консоли;

- короткий вывод: почему баг нестабильный.

---

### Задача 2 — lost updates на `volatile int`

Сделай:

1. `volatile int counter`.

2. 8 потоков.

3. Каждый делает 1_000_000 инкрементов.

4. Сравни expected и actual.

5. Замени на `AtomicInteger`.

Результат:

- expected/actual;

- объяснение, почему lost updates появляются.

---

### Задача 3 — DCL variants

Сделай 4 реализации singleton:

1. broken DCL;

2. DCL с `volatile`;

3. static holder idiom;

4. enum singleton.

Результат:

- таблица trade-offs;

- какой вариант защищаешь на code review и почему.

---

### Задача 4 — safe publication

Сделай 4 способа публикации объекта между потоками:

1. обычное static поле;

2. `volatile` reference;

3. `synchronized`;

4. `ConcurrentHashMap`.

Результат:

- где появляется `happens-before`;

- какой вариант подходит для config snapshot;

- какой вариант плох для mutable state.

---

### Задача 5 — thread dump

Сделай:

1. Запусти busy-loop.

2. Найди PID:

```bash

jps

```

3. Сними thread dump:

```bash

jcmd <pid> Thread.print

```

4. Найди поток в `RUNNABLE`.

5. Исправь код.

6. Повтори.

Результат:

- thread dump до/после;

- короткий incident-style вывод.

---

## Interview questions

1. Что такое Java Memory Model и какую проблему она решает?

2. Почему `happens-before` — это не “реальный порядок выполнения”?

3. Чем visibility отличается от atomicity?

4. Почему `volatile` не делает `counter++` потокобезопасным?

5. Что такое safe publication?

6. Почему `Thread.sleep()` не синхронизирует память?

7. Почему logging или debug может скрыть JMM-баг?

8. Что именно ломает double-checked locking без `volatile`?

9. Как `final` fields связаны с JMM?

10. Что такое `this escape`?

11. Когда `synchronized` лучше `volatile`?

12. Когда `AtomicInteger` лучше `synchronized`?

13. Может ли single-thread-safe рефакторинг сломать multi-thread correctness?

14. Почему JMM не стоит объяснять только через CPU cache?

15. Как бы ты расследовал production incident с worker-thread, который не реагирует на shutdown?

---

## Шпаргалка на 30 секунд

- JMM = правила допустимой видимости и порядка операций между потоками.

- `happens-before` = гарантия, что результат одного действия виден другому.

- `volatile` = visibility + ordering, но не atomicity.

- `synchronized` = visibility + mutual exclusion.

- `final` помогает только при safe construction; `this escape` ломает гарантию.

- Главные ловушки: non-volatile flag, `volatile counter++`, broken DCL, unsafe publication, sleep/yield myths.

---

## Что почитать дальше

1. [JLS Chapter 17 — Threads and Locks](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html)

   Официальная спецификация. Читать `17.3 Sleep and Yield`, `17.4 Memory Model`, `17.4.5 Happens-before Order`, `17.5 final Field Semantics`.

2. [JSR-133 FAQ — Jeremy Manson / Brian Goetz](https://www.cs.umd.edu/~pugh/java/memoryModel/jsr-133-faq.html)

   Практичный FAQ про новую модель памяти Java 5+: `volatile`, `final`, safe publication, broken DCL.

3. [Java Memory Model Pragmatics — Aleksey Shipilev](https://shipilev.net/blog/2014/jmm-pragmatics/)

   Хороший deep dive с примерами, где видно, почему бытовые объяснения JMM часто врут.

4. [JEP 193 — Variable Handles](https://openjdk.org/jeps/193)

   Для Senior+/Staff: VarHandle и memory access modes как более тонкий инструмент после `volatile`/`synchronized`.

5. `Java Concurrency in Practice`, Brian Goetz — главы про shared objects и Java Memory Model.

   Книга старая, но база по visibility, publication и synchronization до сих пор обязательна.

---

## Недостающие смежные темы

- [[04_Concurrency/happens-before|happens-before]] — центральное понятие JMM, лучше вынести в отдельный граф.

- [[04_Concurrency/synchronized & volatile|synchronized и volatile]] — отдельный граф для сравнения гарантий, цены и типичных ошибок.

- [[04_Concurrency/Locks and Atomics|Locks and Atomics]] — переход от monitor-based locking к CAS и atomic classes.

- False Sharing — performance-проблема cache line, не correctness, но часто идёт рядом с JMM.

- VarHandle Memory Access Modes — Senior+/Staff тема: opaque/acquire/release/volatile access.

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]] — нужно связать JMM-баги с реальным production-debugging.

- Virtual Threads and JMM — чтобы не путать virtual threads с изменением memory semantics.

---

## Критерии закрытия темы

- [ ] Могу объяснить JMM за 60 секунд.

- [ ] Могу объяснить `happens-before` без фразы “это просто порядок выполнения”.

- [ ] Могу различать visibility / ordering / atomicity.

- [ ] Могу объяснить `volatile` без мифа “просто main memory”.

- [ ] Могу доказать, что `volatile counter++` ломается.

- [ ] Могу объяснить broken DCL.

- [ ] Могу объяснить safe publication.

- [ ] Могу объяснить final field semantics.

- [ ] Могу разобрать shutdown visibility bug как production incident.

- [ ] Могу снять thread dump и связать его с симптомом.

- [ ] Могу назвать смежные темы: false sharing, VarHandle, atomics, thread dump.

- [ ] Могу ответить на 15 вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Объясняю JMM | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Понимаю happens-before | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Отличаю visibility/atomicity/ordering | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Могу сделать hands-on задачи | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Могу разобрать production case | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[00_Главная/Java Senior Lead Map|Java Senior Lead Map]]

- [[04_Concurrency/happens-before|happens-before]]

- [[04_Concurrency/synchronized & volatile|synchronized и volatile]]

- [[04_Concurrency/Locks and Atomics|Locks and Atomics]]

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

- False Sharing

- VarHandle Memory Access Modes
