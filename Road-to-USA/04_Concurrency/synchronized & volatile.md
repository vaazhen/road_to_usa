---
type: skill
area: Concurrency
level: senior
status: weak
current_score: 2
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - concurrency
related:
---

# Locks and Atomics — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать не “lock плохо, atomic хорошо”, а trade-off: mutual exclusion vs lock-free single-variable updates, visibility vs atomicity, contention, fairness, starvation, CAS loops, ABA, LongAdder, conditions, read/write locks, optimistic reads и production-debugging.

---

## TL;DR

Locks защищают критическую секцию и инварианты над несколькими переменными. Atomics дают неблокирующие атомарные операции над одной переменной/reference через volatile-like memory effects и CAS-style операции. Senior должен выбирать инструмент по форме состояния: если нужен invariant из нескольких полей — lock/immutable snapshot/transaction; если нужен single counter/reference/state flag — atomic; если high-contention metrics — `LongAdder`; если read-mostly структура — возможно `ReadWriteLock`/`StampedLock`, но только после измерений.

---

## Mental model

Представь общий бухгалтерский сейф.

Lock — это ключ от комнаты. Пока один человек внутри, он может поменять сразу несколько документов: баланс, статус, историю операций. Остальные ждут. Зато инвариант “баланс и история согласованы” можно сохранить.

Atomic — это банковский терминал с одной кнопкой “изменить одно значение, если оно всё ещё равно ожидаемому”. Он очень быстрый и не требует заходить в комнату, но работает хорошо только для одной ячейки состояния. Если тебе нужно поменять баланс, статус и историю вместе — один atomic уже не спасает.

`LongAdder` — это не один счётчик, а несколько касс, куда разные потоки складывают инкременты, а потом ты суммируешь. Быстрее под contention, но `sum()` — не строгий атомарный snapshot во время concurrent updates.

Где метафора ломается: lock может быть быстрее atomic-а при низком contention и сложном инварианте, а atomic может быть хуже lock-а, если CAS постоянно проигрывает и крутится в retry-loop. Нет универсально “лучшего” инструмента.

---

## Как это работает внутри

### 1. Что решают locks

Locks дают:

- mutual exclusion;

- visibility через lock/unlock memory semantics;

- возможность защитить invariant над несколькими полями;

- structured critical section;

- coordination через conditions/wait sets.

Пример:

```java

final class Account {

    private long balance;

    private long version;



    private final Object lock = new Object();



    void deposit(long amount) {

        synchronized (lock) {

            balance += amount;

            version++;

        }

    }

}

```

Здесь lock защищает не только `balance`, а invariant `balance + version`.

---

### 2. `synchronized`

`synchronized` использует intrinsic monitor lock объекта.

```java

class Counter {

    private int value;



    synchronized int incrementAndGet() {

        return ++value;

    }

}

```

Плюсы:

- проще syntax;

- automatic unlock при выходе из block/method;

- memory semantics встроены;

- хорош для simple mutual exclusion.

Минусы:

- нельзя `tryLock`;

- нельзя timed lock;

- нельзя interruptible lock acquisition;

- один monitor wait set;

- меньше instrumentation APIs;

- нельзя разделить несколько `Condition`.

---

### 3. `Lock` interface

`Lock` даёт больше гибкости:

- `lock`;

- `lockInterruptibly`;

- `tryLock`;

- `tryLock(timeout)`;

- `unlock`;

- `newCondition`.

Правильный паттерн:

```java

import java.util.concurrent.locks.Lock;

import java.util.concurrent.locks.ReentrantLock;



class Counter {

    private final Lock lock = new ReentrantLock();

    private int value;



    int incrementAndGet() {

        lock.lock();

        try {

            return ++value;

        } finally {

            lock.unlock();

        }

    }

}

```

Senior-нюанс: гибкость = ответственность. Забыл `unlock` в `finally` — получил permanent lock leak.

---

### 4. Memory semantics Lock/unlock

У `Lock` memory semantics как у monitor lock/unlock:

- successful `lock` похож на acquire;

- successful `unlock` похож на release;

- writes до `unlock` видны после subsequent successful `lock` того же lock protocol.

Важно: monitor lock объекта `ReentrantLock` и вызов `lock.lock()` — разные вещи. Не делай:

```java

synchronized (reentrantLock) {

    // это НЕ то же самое, что reentrantLock.lock()

}

```

---

### 5. ReentrantLock

`ReentrantLock` — explicit reentrant mutual exclusion lock.

Фичи:

- reentrancy;

- fair/unfair mode;

- `tryLock`;

- `lockInterruptibly`;

- multiple `Condition`;

- monitoring methods: queue length, owner, hold count.

Fair lock:

```java

new ReentrantLock(true)

```

Trade-off:

- меньше starvation risk;

- часто ниже throughput;

- fairness lock-а не равна fairness scheduler-а.

---

### 6. Conditions

`Condition` — более гибкая версия monitor `wait/notify`, привязанная к `Lock`.

Пример bounded buffer mental model:

- `notEmpty`;

- `notFull`.

Правила:

- await/signal вызываются только при удержанном lock;

- always wait in loop;

- `await` atomically releases lock and re-acquires before returning;

- `signal` не освобождает lock немедленно.

Типовая форма:

```java

lock.lock();

try {

    while (!conditionIsTrue()) {

        condition.await();

    }

    // use state

} finally {

    lock.unlock();

}

```

---

### 7. ReadWriteLock

`ReadWriteLock` разделяет:

- read lock — несколько readers одновременно;

- write lock — exclusive.

Хорошо, когда:

- reads намного больше writes;

- read section достаточно дорогая;

- contention есть;

- write starvation контролируется.

Плохо, когда:

- critical section короткая;

- writes частые;

- read lock upgrade нужен часто;

- overhead больше пользы.

Senior-нюанс: `ReadWriteLock` не магически быстрее `synchronized`. Нужно измерять.

---

### 8. StampedLock

`StampedLock` имеет 3 режима:

- write lock;

- read lock;

- optimistic read.

Optimistic read:

```java

long stamp = lock.tryOptimisticRead();

int x = this.x;

int y = this.y;



if (!lock.validate(stamp)) {

    stamp = lock.readLock();

    try {

        x = this.x;

        y = this.y;

    } finally {

        lock.unlockRead(stamp);

    }

}

```

Senior-нюансы:

- stamp обязателен для unlock/validate;

- optimistic read может увидеть inconsistent state;

- надо читать в local variables и validate;

- StampedLock не reentrant;

- неправильное использование хуже обычного lock-а.

---

### 9. Atomics

`java.util.concurrent.atomic` — toolkit для lock-free thread-safe programming on single variables.

Классы:

- `AtomicBoolean`;

- `AtomicInteger`;

- `AtomicLong`;

- `AtomicReference`;

- atomic arrays;

- field updaters;

- `AtomicStampedReference`;

- `AtomicMarkableReference`;

- `LongAdder`;

- `LongAccumulator`.

Пример:

```java

import java.util.concurrent.atomic.AtomicInteger;



class Counter {

    private final AtomicInteger value = new AtomicInteger();



    int incrementAndGet() {

        return value.incrementAndGet();

    }

}

```

---

### 10. CAS

CAS = compare-and-set / compare-and-exchange style operation.

Идея:

```text

если текущее значение == expected,

то заменить на newValue атомарно

иначе не менять

```

Пример:

```java

import java.util.concurrent.atomic.AtomicReference;



class Holder {

    private final AtomicReference<String> ref = new AtomicReference<>("A");



    boolean changeAtoB() {

        return ref.compareAndSet("A", "B");

    }

}

```

CAS хорош для:

- state machines;

- single reference update;

- counters;

- lazy initialization;

- lock-free structures.

Но CAS loops могут страдать под contention.

---

### 11. CAS loop

Пример update через CAS:

```java

import java.util.concurrent.atomic.AtomicInteger;



class Counter {

    private final AtomicInteger value = new AtomicInteger();



    int addPositive(int delta) {

        while (true) {

            int current = value.get();

            int next = current + delta;



            if (next < 0) {

                throw new IllegalStateException();

            }



            if (value.compareAndSet(current, next)) {

                return next;

            }

        }

    }

}

```

Senior-нюанс:

- update function может выполниться несколько раз;

- она должна быть side-effect-free;

- under high contention loop может долго проигрывать;

- надо думать о backoff/alternative design.

---

### 12. ABA problem

ABA:

1. Thread 1 читает value = A.

2. Thread 2 меняет A → B → A.

3. Thread 1 делает CAS A → C и думает, что ничего не менялось.

Проблема особенно важна для lock-free structures.

Решения:

- version stamp;

- `AtomicStampedReference`;

- `AtomicMarkableReference`;

- immutable nodes + safe reclamation;

- higher-level locks/queues.

Senior-нюанс: для обычного counter ABA часто не проблема, для reference/state machine — может быть.

---

### 13. AtomicReference for immutable snapshot

Хороший pattern:

```java

import java.util.List;

import java.util.concurrent.atomic.AtomicReference;



record Config(List<String> flags) {}



class ConfigHolder {

    private final AtomicReference<Config> current = new AtomicReference<>();



    Config get() {

        return current.get();

    }



    void update(Config next) {

        current.set(next);

    }

}

```

Если `Config` immutable, atomic reference replacement даёт простой и безопасный snapshot.

Если `Config` mutable, atomic reference не делает внутренности thread-safe.

---

### 14. LongAdder

`LongAdder` лучше `AtomicLong` при частых increments под contention для metrics/statistics.

```java

import java.util.concurrent.atomic.LongAdder;



class Metrics {

    private final LongAdder requests = new LongAdder();



    void increment() {

        requests.increment();

    }



    long count() {

        return requests.sum();

    }

}

```

Trade-off:

- выше throughput under contention;

- больше memory;

- `sum()` не строгий atomic snapshot при concurrent updates;

- не подходит для fine-grained synchronization control.

---

### 15. AtomicLong vs LongAdder

`AtomicLong` лучше, когда:

- нужен single linearizable value;

- read имеет строгий смысл;

- contention низкий/средний;

- CAS failure rate приемлем.

`LongAdder` лучше, когда:

- много threads часто increment;

- значение нужно для metrics/statistics;

- строгий моментальный snapshot не нужен;

- acceptable eventual-ish measurement.

---

### 16. Locks vs Atomics

Выбирай lock, если:

- нужно изменить несколько переменных атомарно;

- нужно проверить сложный invariant;

- нужна condition/waiting;

- critical section включает несколько действий;

- проще доказать корректность через lock.

Выбирай atomic, если:

- одна переменная/reference;

- update простой;

- можно выразить через CAS;

- function side-effect-free;

- contention не делает CAS-loop бессмысленным;

- нужна low-latency non-blocking path.

---

### 17. Atomics не заменяют transaction

Плохо:

```java

AtomicInteger balance = new AtomicInteger();

AtomicInteger reserved = new AtomicInteger();

```

Если надо атомарно изменить `balance` и `reserved`, два отдельных atomics не дают общий invariant.

Варианты:

- lock;

- immutable state object в `AtomicReference`;

- database transaction;

- actor/message processing;

- STM-like approach.

---

### 18. False sharing

False sharing возникает, когда независимые hot variables лежат на одной cache line и разные CPU cores постоянно инвалидируют её.

Senior backend обычно:

- должен знать, что это performance-level проблема;

- чаще встречается в high-performance counters/queues;

- `LongAdder` снижает contention через striping;

- premature padding без profiling — не надо.

---

### 19. Lock contention diagnostics

Смотреть:

- thread dump: `BLOCKED`, waiting on lock;

- JFR lock events;

- executor saturation;

- CPU profile;

- blocked/waited time;

- lock queue length у `ReentrantLock`;

- p95/p99 latency критических секций;

- amount of time inside lock.

Senior-нюанс: измерять надо не только “сколько lock acquisitions”, а сколько времени держим lock и кто ждёт.

---

### 20. External calls under lock

Нельзя держать lock во время:

- HTTP call;

- DB call;

- filesystem IO;

- logging appender с blocking output;

- callback/listener invocation;

- user-provided function;

- unknown framework call.

Это превращает unpredictable latency во lock contention и может создать deadlock/livelock/starvation.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Объясни, что locks и atomics решают разные формы shared state.

2. Locks — mutual exclusion + visibility + multi-variable invariants.

3. Atomics — lock-free atomic access/update для single variable/reference.

4. `synchronized` прост, `ReentrantLock` гибче: tryLock, interruptible, fairness, conditions, monitoring.

5. `ReadWriteLock`/`StampedLock` полезны для read-mostly, но требуют измерений.

6. CAS хорош, но CAS loop должен быть side-effect-free и может страдать under contention.

7. `AtomicLong` vs `LongAdder`: strict single value vs scalable metrics.

8. Назови production-риски: forgot unlock, external calls under lock, condition without loop, atomic на mutable object, ABA, false sharing, lock contention.

---

## Production case

Сценарий для самостоятельного разбора:

> В сервисе был rate limiter на `AtomicInteger current`. При входе request делал `incrementAndGet`, при выходе `decrementAndGet`. Потом добавили условие: если текущая нагрузка выше лимита и пользователь не premium — отклонять. Логику сделали несколькими отдельными atomic operations. Под нагрузкой часть request-ов проходила сверх лимита, а часть premium request-ов отклонялась. Команда решила заменить всё на `LongAdder`, после чего стало ещё хуже: `sum()` не давал строгого snapshot.

Разбери сам:

1. Где был multi-variable/multi-step invariant?

2. Почему отдельные atomic operations не дают transaction?

3. Почему `LongAdder` не подходит для строгого admission control?

4. Как переписать через lock?

5. Как переписать через immutable state + `AtomicReference`?

6. Какой вариант проще доказать?

7. Какой вариант лучше под high contention?

8. Какие метрики нужны?

9. Какой стресс-тест написать?

10. Что добавить в code review checklist?

Ожидаемый Senior-вывод: atomics хороши для single-variable state, но admission control с условиями и несколькими состояниями часто требует lock или atomic immutable state machine.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Lock — это не только mutual exclusion, но и memory visibility**

   `unlock`/`lock` создают happens-before relation.

2. **ReentrantLock не “быстрее synchronized по умолчанию”**

   Его берут ради возможностей: tryLock, interruptible acquisition, conditions, fairness, monitoring.

3. **Fairness — throughput trade-off**

   Fair lock уменьшает starvation variance, но часто снижает throughput.

4. **Atomic ≠ multi-field safety**

   Два `AtomicInteger` не дают общий атомарный invariant.

5. **CAS loop function может выполняться много раз**

   Нельзя делать side effects внутри update function.

6. **LongAdder — не строгий counter для control flow**

   Он хорош для statistics/metrics under contention, но `sum()` не atomic snapshot.

7. **StampedLock optimistic read fragile**

   Нужно validate, читать в locals и быть готовым к inconsistent state до validation.

8. **Condition всегда wait-in-loop**

   Spurious wakeups, missed signals, changed condition — всё это реальные причины.

---

## Типичные ошибки и антипаттерны

### 1. `unlock` не в finally

```java

lock.lock();

doWork();

lock.unlock();

```

Почему плохо:

- exception в `doWork` оставит lock захваченным;

- остальные потоки зависнут;

- всегда `try/finally`.

---

### 2. External call under lock

```java

lock.lock();

try {

    remoteClient.call();

} finally {

    lock.unlock();

}

```

Почему плохо:

- remote latency держит lock;

- timeout/retry усиливает contention;

- возможны deadlock/starvation.

---

### 3. Condition без loop

```java

lock.lock();

try {

    if (!ready) {

        condition.await();

    }

    useState();

} finally {

    lock.unlock();

}

```

Почему плохо:

- spurious wakeup;

- другой поток мог изменить condition;

- нужен `while`.

---

### 4. AtomicInteger для multi-step check-then-act

```java

if (counter.get() < limit) {

    counter.incrementAndGet();

}

```

Почему плохо:

- между get и increment другой поток может изменить counter;

- нужен CAS loop, semaphore, lock или другой protocol.

---

### 5. AtomicReference на mutable object

```java

AtomicReference<List<String>> ref = new AtomicReference<>(new ArrayList<>());

ref.get().add("x");

```

Почему плохо:

- atomic reference защищает замену reference;

- не защищает внутренности mutable object;

- нужен immutable snapshot или lock.

---

### 6. LongAdder для точного лимита

```java

if (adder.sum() < limit) {

    adder.increment();

}

```

Почему плохо:

- `sum()` не atomic snapshot under concurrent updates;

- check-then-act race;

- LongAdder не admission-control primitive.

---

### 7. Fair lock “на всякий случай”

```java

new ReentrantLock(true);

```

Почему спорно:

- снижает starvation risk;

- может сильно снизить throughput;

- нужно SLA/метрики/benchmark обоснование.

---

### 8. StampedLock optimistic read без validate

```java

long stamp = lock.tryOptimisticRead();

int x = this.x;

int y = this.y;

return distance(x, y); // validate забыли

```

Почему плохо:

- данные могут быть inconsistent;

- optimistic read может быть invalidated writer-ом;

- validate обязателен.

---

### 9. Side effects в CAS update function

```java

atomic.updateAndGet(current -> {

    sendEmail();

    return current + 1;

});

```

Почему плохо:

- function может быть вызвана повторно;

- email может уйти несколько раз;

- update function должна быть pure/side-effect-free.

---

### 10. Смешивание разных sync mechanisms для одного state

```java

synchronized void write() { value++; }



int read() { return atomic.get(); }

```

Почему плохо:

- разные mechanisms не защищают один invariant автоматически;

- сложно доказать HB/atomicity;

- нужен единый protocol.

---

## Практика руками

### Задача 1 — synchronized vs ReentrantLock

Реализуй counter двумя способами:

1. `synchronized`;

2. `ReentrantLock`.

Результат:

- одинаковая корректность;

- где код проще;

- какие возможности даёт `ReentrantLock`, которых нет у synchronized.

---

### Задача 2 — tryLock timeout

Сделай transfer между accounts через `tryLock(timeout)`.

Результат:

- не допустить deadlock;

- обработать failure;

- добавить backoff;

- объяснить, где может появиться livelock.

---

### Задача 3 — Condition bounded buffer

Реализуй bounded buffer через:

- `ReentrantLock`;

- `notEmpty`;

- `notFull`;

- wait in while loop.

Результат:

- producer/consumer test;

- объяснить, почему два condition лучше одного wait set;

- показать bug при `if` вместо `while`.

---

### Задача 4 — AtomicInteger counter

8 threads делают по 1_000_000 increments.

Сравни:

- plain int;

- volatile int;

- synchronized;

- AtomicInteger;

- LongAdder.

Результат:

- expected/actual;

- time;

- где correctness;

- где throughput.

---

### Задача 5 — CAS loop

Реализуй bounded counter:

```java

increment only if value < limit

```

через CAS loop.

Результат:

- stress test;

- объяснить, почему `get` + `incrementAndGet` сломан;

- сделать update function side-effect-free.

---

### Задача 6 — AtomicReference immutable snapshot

Создай immutable record:

```java

record State(int active, int rejected) {}

```

Обновляй через `AtomicReference<State>` CAS loop.

Результат:

- multi-field update атомарен как replacement;

- сравни с lock version;

- где проще читать.

---

### Задача 7 — ABA demo

Смоделируй A→B→A update через `AtomicReference`.

Результат:

- показать, почему CAS может не заметить промежуточное изменение;

- исправить через `AtomicStampedReference`;

- объяснить, где ABA реально опасен.

---

### Задача 8 — LongAdder frequency map

Сделай:

```java

ConcurrentHashMap<String, LongAdder>

```

Потоки инкрементят случайные ключи.

Результат:

- throughput vs AtomicLong;

- объяснить `sum()` limitation;

- почему pattern хорош для metrics.

---

### Задача 9 — ReadWriteLock benchmark-light

Сделай read-mostly map wrapper:

- `synchronized`;

- `ReentrantReadWriteLock`.

Нагрузка:

- 95% reads;

- 5% writes;

- потом 50/50.

Результат:

- где RWL помогает;

- где overhead съедает пользу;

- почему нужен benchmark.

---

### Задача 10 — StampedLock optimistic read

Реализуй point `(x,y)`:

- writer меняет x/y;

- optimistic read считает distance;

- validate;

- fallback на read lock.

Результат:

- правильный код;

- версия без validate;

- объяснить fragility.

---

### Задача 11 — lock contention thread dump/JFR

Сделай lock, который держится 5 секунд, и 50 threads, которые ждут.

Результат:

- thread dump;

- найти BLOCKED/WAITING;

- добавить ReentrantLock queue metrics;

- описать incident symptoms.

---

### Задача 12 — external call under lock

Сделай lock + `Thread.sleep(1000)` внутри.

Потом вынеси sleep за lock.

Результат:

- latency до/после;

- throughput;

- объяснить, почему IO под lock плохо.

---

## Interview questions

1. Чем lock отличается от atomic?

2. Что даёт `synchronized`?

3. Какие memory semantics у lock/unlock?

4. Чем `ReentrantLock` отличается от `synchronized`?

5. Когда использовать `ReentrantLock` вместо `synchronized`?

6. Зачем `tryLock`?

7. Зачем `lockInterruptibly`?

8. Что такое reentrant lock?

9. Что такое fairness у lock-а?

10. Почему fair lock может быть медленнее?

11. Что такое `Condition`?

12. Чем `Condition` отличается от `wait/notify`?

13. Почему `await` нужно делать в while loop?

14. Что такое `ReadWriteLock`?

15. Когда `ReadWriteLock` полезен?

16. Когда `ReadWriteLock` вреден?

17. Что такое `StampedLock`?

18. Что такое optimistic read?

19. Почему optimistic read fragile?

20. Почему StampedLock не стоит использовать без причины?

21. Что такое atomic variable?

22. Что такое CAS?

23. Что такое CAS loop?

24. Почему CAS loop function должна быть pure?

25. Что такое ABA problem?

26. Как решать ABA?

27. Чем `AtomicInteger` отличается от volatile int?

28. Почему volatile int++ не атомарен?

29. Когда использовать `AtomicReference`?

30. Почему AtomicReference на mutable object опасен?

31. Когда использовать immutable snapshot + AtomicReference?

32. Что такое `LongAdder`?

33. Когда `LongAdder` лучше `AtomicLong`?

34. Почему `LongAdder.sum()` не строгий snapshot?

35. Почему LongAdder плох для rate limit/admission control?

36. Что такое false sharing?

37. Как диагностировать lock contention?

38. Что смотреть в thread dump?

39. Что смотреть в JFR?

40. Почему external call under lock опасен?

41. Почему два atomics не дают общий invariant?

42. Когда lock проще и безопаснее CAS?

43. Когда atomic лучше lock-а?

44. Как выбрать между synchronized, ReentrantLock, AtomicInteger, LongAdder?

45. Как virtual threads меняют разговор про locks?

---

## Follow-up вопросы с подвохом

1. Если AtomicInteger thread-safe, можно ли через него безопасно управлять двумя связанными полями?

2. Если ReentrantLock fair, значит ли это, что OS scheduler тоже fair?

3. Если `tryLock()` не ждёт, значит ли это, что deadlock невозможен?

4. Как `tryLock` может привести к livelock?

5. Если StampedLock optimistic read быстрее, почему не использовать его везде?

6. Что будет, если забыть `unlockRead(stamp)`?

7. Почему `Condition.signal()` не означает, что ожидающий поток сразу продолжит?

8. Почему `if` вокруг `await` ломается?

9. Может ли `LongAdder.sum()` вернуть значение без последних increments?

10. Почему `AtomicReference<List<T>>` не делает `List` потокобезопасным?

11. Почему CAS может быть хуже lock-а под высоким contention?

12. Почему side effect внутри `updateAndGet` может выполниться несколько раз?

13. Почему lock-free не значит wait-free?

14. Почему synchronized иногда быстрее, чем кажется?

15. Почему external callback под lock — red flag?

16. Почему logging под lock может стать проблемой?

17. Почему `synchronized(lockObj)` и `reentrantLock.lock()` нельзя смешивать?

18. Почему virtual threads не отменяют deadlock?

19. Почему pinning/locks и contention — разные проблемы?

20. Как объяснить выбор lock vs atomic в design review?

---

## Шпаргалка на 30 секунд

- Lock = critical section + visibility + multi-variable invariant.

- Atomic = lock-free atomic update для single variable/reference.

- `synchronized` проще; `ReentrantLock` гибче: tryLock, interruptible, conditions, fairness, monitoring.

- `unlock` всегда в `finally`.

- `Condition.await` всегда в `while`.

- `ReadWriteLock` полезен только при read-mostly и реальном contention.

- `StampedLock` optimistic read быстрый, но fragile и требует validate.

- CAS loop function должна быть side-effect-free.

- ABA решается stamp/version/mark.

- `LongAdder` хорош для metrics under contention, но `sum()` не atomic snapshot.

- AtomicReference безопасен для immutable snapshot, не для мутации внутренностей.

---

## Что почитать дальше

1. [Oracle Java 25 — `Lock`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html)

   База explicit locks: `lock`, `tryLock`, timed/interruptible acquisition, `Condition`, memory synchronization.

2. [Oracle Java 25 — `ReentrantLock`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)

   Reentrancy, fairness, queue/hold-count monitoring, try/finally idiom.

3. [Oracle Java 25 — `Condition`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Condition.html)

   Для producer/consumer, await/signal, wait-in-loop discipline.

4. [Oracle Java 25 — `ReentrantReadWriteLock`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html)

   Read/write lock trade-offs and instrumentation.

5. [Oracle Java 25 — `StampedLock`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/StampedLock.html)

   Write/read/optimistic read modes, stamps, validation, fragility.

6. [Oracle Java 25 — `java.util.concurrent.atomic`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/package-summary.html)

   Atomic classes as lock-free toolkit for single variables and arrays.

7. [Oracle Java 25 — `LongAdder`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html)

   High-contention counters, frequency map pattern, non-snapshot `sum`.

8. `Java Concurrency in Practice`, Brian Goetz — locks, atomics, explicit locks, performance and liveness.

   Читать как архитектурную базу, не как API reference.

---

## Недостающие смежные темы

- [[04_Concurrency/happens-before|Happens-before]]

- [[04_Concurrency/Java Memory Model|Java Memory Model]]

- [[04_Concurrency/Deadlock, Livelock, Starvation|Deadlock Livelock Starvation]]

- ReentrantLock and Conditions

- ReadWriteLock

- StampedLock

- Atomic Classes

- CAS and ABA

- LongAdder vs AtomicLong

- False Sharing

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

- JFR Lock Profiling

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- Immutable Snapshot Pattern

---

## Критерии закрытия темы

- [ ] Могу объяснить lock vs atomic за 60 секунд.

- [ ] Могу объяснить memory semantics lock/unlock.

- [ ] Могу выбрать между synchronized и ReentrantLock.

- [ ] Могу написать lock/unlock с finally.

- [ ] Могу объяснить fairness trade-off.

- [ ] Могу написать Condition bounded buffer.

- [ ] Могу объяснить ReadWriteLock trade-offs.

- [ ] Могу объяснить StampedLock optimistic read и validate.

- [ ] Могу объяснить CAS и CAS loop.

- [ ] Могу объяснить ABA.

- [ ] Могу выбрать AtomicLong vs LongAdder.

- [ ] Могу объяснить, почему LongAdder не для strict control flow.

- [ ] Могу объяснить AtomicReference immutable snapshot pattern.

- [ ] Могу выполнить hands-on задачи 3, 4, 5, 6, 7, 8, 10.

- [ ] Могу ответить на 35+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Locks model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| ReentrantLock/Condition | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| ReadWrite/StampedLock | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Atomics/CAS | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| LongAdder/metrics | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production debugging | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]

- [[04_Concurrency/happens-before|Happens-before]]

- [[04_Concurrency/Java Memory Model|Java Memory Model]]

- [[04_Concurrency/Deadlock, Livelock, Starvation|Deadlock Livelock Starvation]]

- ReentrantLock and Conditions

- ReadWriteLock

- StampedLock

- Atomic Classes

- CAS and ABA

- LongAdder vs AtomicLong

- False Sharing

- [[05_JVM_Performance_Debug/Thread Dump Analysis|Thread Dump Analysis]]

- JFR Lock Profiling

- [[04_Concurrency/Virtual Threads|Virtual Threads]]

- Immutable Snapshot Pattern
