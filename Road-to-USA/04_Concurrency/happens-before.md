---
type: skill
area: Concurrency
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - concurrency
related:
---

# Happens-before — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать `happens-before` не как красивую фразу из JMM, а как практическое правило видимости и порядка между thread-ами: когда один поток обязан увидеть запись другого, когда нет, и почему `sleep`, `yield`, logs, timing и “у меня работает” не являются synchronization.

---

## TL;DR

`happens-before` — частичный порядок действий в Java Memory Model. Если действие A happens-before действию B, то эффекты A видимы B и упорядочены перед B. Главные источники HB: program order внутри одного потока, `synchronized` unlock→lock на том же monitor, volatile write→read той же переменной, `Thread.start`, `Thread.join`, thread termination detection, interrupt detection, final field semantics, а также memory consistency effects из `java.util.concurrent`.

Senior должен уметь строить HB-граф, а не просто говорить “volatile обеспечивает видимость”.

---

## Mental model

Представь два потока как двух сотрудников, которые пишут заметки на досках в разных комнатах.

Без synchronization каждый может видеть старую копию чужой доски, потому что JVM, CPU и compiler имеют право оптимизировать чтения/записи, кешировать значения и переупорядочивать действия, если это не ломает поведение одного потока.

`happens-before` — это официальная “цепочка доставки”. Если запись попала в цепочку HB до чтения, второй поток обязан видеть эффекты первого так, как разрешает JMM. Если цепочки нет — чтение может увидеть старое значение, новое значение, а иногда поведение будет выглядеть парадоксально.

Где метафора ломается: HB не говорит, что инструкции физически выполнились в таком порядке на процессоре. HB говорит, что результат выполнения должен быть совместим с этим порядком. Это specification-level отношение, а не буквально timestamp.

---

## Как это работает внутри

### 1. Happens-before — это partial order

Если `hb(A, B)`, то:

- A видимо B;

- A упорядочено перед B;

- B не может легально вести себя так, будто эффекты A полностью отсутствуют, если речь про данные, связанные этой HB-цепочкой.

Но:

- HB — не обязательно physical execution order;

- HB — не global total order всех действий;

- отсутствие HB не означает, что запись точно не будет видна;

- отсутствие HB означает, что у тебя нет гарантии.

---

### 2. Program order

Внутри одного thread-а действия ordered by program order.

```java

int x = 1;

int y = x + 1;

```

Для одного потока всё выглядит как обычная последовательная программа.

Но program order одного thread-а сам по себе не делает записи видимыми другому thread-у.

---

### 3. Synchronizes-with → happens-before

Многие HB edges возникают через `synchronizes-with`.

Если действие A synchronizes-with действие B, то A happens-before B.

Главные synchronizes-with edges:

- unlock monitor → subsequent lock того же monitor;

- volatile write → subsequent volatile read той же variable;

- `Thread.start()` → первые действия started thread;

- final action thread → successful `join()` / termination detection;

- interrupt → detection of interrupt;

- default initialization → первые действия thread-ов.

Senior-нюанс: `synchronizes-with` — это не то же самое, что `happens-before`. HB — transitive closure из program order + synchronizes-with.

---

### 4. Transitivity

Если:

```text

A happens-before B

B happens-before C

```

то:

```text

A happens-before C

```

Это главное практическое свойство.

Пример:

```java

// Thread 1

data = new Data();

ready = true; // volatile write



// Thread 2

if (ready) {  // volatile read

    use(data);

}

```

Записи до volatile write в Thread 1 становятся видимыми после volatile read в Thread 2 через transitive HB.

---

### 5. Volatile write → volatile read

```java

class StopFlag {

    private volatile boolean stopped;



    void stop() {

        stopped = true;

    }



    void run() {

        while (!stopped) {

            // work

        }

    }

}

```

Гарантия:

- write `stopped = true` happens-before subsequent read `stopped == true`;

- записи до volatile write тоже видимы после volatile read через transitivity.

Но volatile не делает compound operations атомарными:

```java

volatile int counter;



counter++; // read + modify + write, не атомарно

```

---

### 6. Monitor unlock → monitor lock

```java

class Holder {

    private int value;

    private final Object lock = new Object();



    void write() {

        synchronized (lock) {

            value = 42;

        }

    }



    int read() {

        synchronized (lock) {

            return value;

        }

    }

}

```

Гарантия:

- unlock `lock` после `write` happens-before последующий lock `lock` в `read`;

- важно: тот же самый monitor;

- если читать без того же lock-а, guarantee теряется.

Senior-нюанс: `synchronized` — это не только mutual exclusion, но и visibility/order.

---

### 7. Thread.start

```java

class Example {

    int value;



    void run() {

        value = 42;



        Thread t = new Thread(() -> {

            System.out.println(value);

        });



        t.start();

    }

}

```

Все действия до `start()` в starting thread happen-before действия в started thread.

Значит started thread увидит корректно published значения, записанные до `start`, при нормальной структуре объекта.

---

### 8. Thread.join

```java

class Example {

    int result;



    void run() throws InterruptedException {

        Thread t = new Thread(() -> result = 42);



        t.start();

        t.join();



        System.out.println(result);

    }

}

```

Все действия thread-а happen-before успешный возврат другого thread-а из `join()` на этом thread-е.

Значит после `join()` caller видит записи завершившегося thread-а.

---

### 9. Final fields и safe construction

`final` fields имеют специальные JMM-гарантии, если object properly constructed и `this` не утёк из constructor.

```java

final class User {

    private final long id;

    private final String email;



    User(long id, String email) {

        this.id = id;

        this.email = email;

    }

}

```

Если объект безопасно сконструирован, другие thread-ы могут увидеть корректные значения final fields даже без явной synchronization.

Но если `this` escape-нулся из constructor:

```java

class Broken {

    static Broken published;



    final int x;



    Broken() {

        published = this; // this escape

        x = 42;

    }

}

```

гарантии ломаются.

---

### 10. Safe publication

Safe publication — это способ передать reference на объект другому thread-у так, чтобы тот увидел корректное состояние объекта.

Типичные способы:

- записать reference в `volatile` field;

- записать reference под lock и читать под тем же lock;

- инициализировать static final field;

- передать через thread-safe collection;

- передать через `BlockingQueue`;

- завершить task и получить через `Future.get`;

- использовать `CompletableFuture`/concurrent utilities с documented memory consistency effects.

---

### 11. Data race

Data race есть, если:

- два thread-а обращаются к одной shared variable;

- хотя бы один access — write;

- accesses conflicting;

- они не ordered by happens-before.

Пример:

```java

class BrokenCounter {

    int count;



    void inc() {

        count++;

    }

}

```

Если `inc` вызывается из нескольких thread-ов без synchronization, есть data race.

Senior-нюанс: data race не всегда сразу виден как “сломанный count”. Иногда всё “работает” в тестах, но JMM гарантий нет.

---

### 12. Correctly synchronized program

Если программа correctly synchronized и не содержит data races, её поведение выглядит sequentially consistent.

Это не значит, что вся программа логически правильная.

Пример:

- каждый access защищён lock-ом;

- но бизнес-инвариант из нескольких операций всё равно может быть неверным;

- atomicity на уровне JMM не равна transaction/business atomicity.

---

### 13. Что НЕ создаёт happens-before

Не создают HB сами по себе:

- `Thread.sleep`;

- `Thread.yield`;

- `Thread.onSpinWait`;

- `System.out.println`;

- logging;

- “прошло много времени”;

- CPU context switch;

- debugger breakpoint;

- чтение обычного non-volatile field;

- обычный method call;

- `boolean` flag без volatile/sync;

- `HashMap`/`ArrayList` обычные операции;

- “у меня на x86 работает”.

Senior-правило: timing is not synchronization.

---

### 14. `sleep` не чинит visibility bug

Broken:

```java

class Worker {

    boolean done;



    void run() throws InterruptedException {

        while (!done) {

            Thread.sleep(100);

        }

    }



    void stop() {

        done = true;

    }

}

```

`Thread.sleep` не имеет synchronization semantics. Compiler может прочитать `done` один раз и переиспользовать значение.

Fix:

- `volatile boolean done`;

- synchronized access;

- `AtomicBoolean`;

- higher-level cancellation mechanism.

---

### 15. java.util.concurrent memory consistency effects

Многие классы из `java.util.concurrent` документируют memory consistency effects.

Практические examples:

- actions before submitting task to executor happen-before actions in task;

- actions in task happen-before successful `Future.get`;

- putting into `BlockingQueue` happens-before taking that element;

- releasing/acquiring synchronizers создаёт ordering;

- concurrent collections обычно имеют per-element/per-key HB relations.

Senior-нюанс: читать API docs конкретного класса. Не все concurrent structures дают global snapshot guarantee.

---

### 16. ConcurrentHashMap per-key happens-before

Для `ConcurrentHashMap`: retrieval for a key bears a happens-before relation with the associated insertion/update for that key.

Практический смысл:

- если `put(k, v)` завершился до `get(k)`, то `get` для этого key видит published value согласно per-key relation;

- но map как целое не даёт atomic snapshot;

- итераторы weakly consistent.

---

### 17. Atomic classes

`AtomicInteger`, `AtomicReference`, `AtomicBoolean` и другие atomics дают atomic read-modify-write операции и volatile-like memory effects.

Пример:

```java

import java.util.concurrent.atomic.AtomicBoolean;



class StopFlag {

    private final AtomicBoolean stopped = new AtomicBoolean();



    void stop() {

        stopped.set(true);

    }



    boolean isStopped() {

        return stopped.get();

    }

}

```

Senior-нюанс: atomics полезны для single-variable state. Для invariant over multiple variables нужен lock, immutable snapshot, transaction или другой protocol.

---

### 18. Locks API

`Lock.lock()` / `unlock()` у `java.util.concurrent.locks` имеют memory semantics как monitor lock/unlock.

```java

lock.lock();

try {

    shared = 42;

} finally {

    lock.unlock();

}

```

Важно:

- всегда `unlock` в `finally`;

- тот же lock object;

- не смешивать разные locks для одной переменной.

---

### 19. VarHandle fences

В advanced-level Java есть `VarHandle` и fences/acquire/release/opaque access modes.

Senior backend usually:

- не обязан писать это каждый день;

- обязан знать, что это low-level API;

- не должен заменять `volatile`/locks/atomics на fences без серьёзной причины и тестов.

---

### 20. Happens-before не равен atomicity

Пример:

```java

volatile int count;



void inc() {

    count++;

}

```

Volatile гарантирует visibility/order для отдельных read/write, но `count++` — это три шага:

1. read;

2. add;

3. write.

Два thread-а могут потерять update.

Fix:

- `AtomicInteger.incrementAndGet`;

- `LongAdder` для metrics under contention;

- lock;

- reduce shared mutation.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Что такое `happens-before`.

2. Скажи, что это partial order из JMM, а не физический timestamp.

3. Объясни visibility + ordering.

4. Назови источники HB: program order, volatile, monitor lock/unlock, start/join, final fields, interrupt, j.u.c.

5. Объясни transitivity.

6. Объясни data race как conflicting accesses not ordered by HB.

7. Назови, что не создаёт HB: sleep/yield/log/time.

8. Назови production-case: non-volatile stop flag, unsafe publication, broken DCL, executor/Future handoff.

9. Раздели visibility/order и atomicity.

---

## Production case

Сценарий для самостоятельного разбора:

> В сервисе был background worker с полем `boolean running = true`. Shutdown endpoint выставлял `running = false`, но worker иногда не останавливался в production. Разработчик добавил `Thread.sleep(100)` в loop, и локально “стало работать”. На production после очередного релиза worker снова завис, pod долго не завершался, Kubernetes убивал его по SIGKILL.

Разбери сам:

1. Где data race?

2. Почему обычный boolean не даёт visibility guarantee?

3. Почему `Thread.sleep` не создаёт happens-before?

4. Почему локально могло работать?

5. Какие оптимизации JVM/CPU возможны?

6. Как исправить через `volatile`?

7. Как исправить через `AtomicBoolean`?

8. Как исправить через interruption?

9. Как правильно связать с graceful shutdown?

10. Как написать тест/JCStress-like experiment?

11. Какие метрики/logs добавить?

12. Что записать в code review checklist?

Ожидаемый Senior-вывод: shutdown flag — это inter-thread communication, а значит нужен explicit synchronization.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Happens-before — это не “код выше выполнится раньше”**

   Это JMM relation, которая задаёт visibility/order между actions.

2. **Volatile — не только visibility, но и ordering**

   Записи до volatile write становятся видимыми после соответствующего volatile read через transitivity.

3. **Synchronized — не только mutual exclusion**

   Monitor unlock/lock даёт memory visibility.

4. **Absence of HB не значит “точно сломается”**

   Это значит “нет гарантии”. На твоей машине может работать годами и умереть после JIT/CPU/load change.

5. **HB не делает compound operation атомарной**

   `volatile int++` всё ещё race.

6. **Sleep/yield/onSpinWait не synchronization**

   Они могут влиять на scheduling/performance, но не задают visibility guarantee.

7. **Safe publication — отдельная тема**

   Даже immutable-looking object может быть неправильно опубликован.

8. **JUC memory consistency надо читать в API docs**

   Executor, Future, BlockingQueue, ConcurrentHashMap дают полезные HB edges, но у каждого свои границы.

---

## Типичные ошибки и антипаттерны

### 1. Non-volatile stop flag

```java

class Worker {

    private boolean stopped;



    void stop() {

        stopped = true;

    }



    void work() {

        while (!stopped) {

            doWork();

        }

    }



    void doWork() {

    }

}

```

Почему плохо:

- write из одного thread-а и read из другого не ordered by HB;

- worker может не увидеть update;

- compiler/JIT может оптимизировать read.

---

### 2. `sleep` как “синхронизация”

```java

while (!done) {

    Thread.sleep(100);

}

```

Почему плохо:

- `sleep` не освобождает monitor;

- `sleep` не flush-ит writes;

- `sleep` не заставляет reload field;

- timing is not synchronization.

---

### 3. Volatile counter

```java

volatile int count;



void increment() {

    count++;

}

```

Почему плохо:

- volatile read/write видимы;

- но read-modify-write не атомарен;

- потерянные updates возможны.

---

### 4. Разные locks для одной переменной

```java

class Broken {

    private int value;

    private final Object writeLock = new Object();

    private final Object readLock = new Object();



    void write() {

        synchronized (writeLock) {

            value = 42;

        }

    }



    int read() {

        synchronized (readLock) {

            return value;

        }

    }

}

```

Почему плохо:

- unlock writeLock не HB lock readLock;

- нужен тот же monitor/lock для protected variable.

---

### 5. Unsafe publication

```java

class Holder {

    int x;

}



class Broken {

    Holder holder;



    void init() {

        Holder h = new Holder();

        h.x = 42;

        holder = h; // обычная запись

    }



    int read() {

        return holder.x;

    }

}

```

Почему плохо:

- reference может стать видимой без гарантии видимости внутреннего состояния;

- нужен safe publication через volatile/lock/static final/concurrent handoff.

---

### 6. Broken double-checked locking

```java

class Singleton {

    private static Singleton instance;



    static Singleton getInstance() {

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

Почему плохо:

- без `volatile` publication reference может быть reordered/observed некорректно;

- fix: `private static volatile Singleton instance;`

- или initialization-on-demand holder.

---

### 7. Logging как memory barrier

```java

shared = 42;

log.info("updated");

ready = true;

```

Почему плохо:

- logging может случайно синхронизировать внутри implementation;

- нельзя опираться на side effect библиотеки как на JMM contract;

- после замены logger/config поведение может измениться.

---

### 8. `HashMap` как handoff между потоками

```java

Map<String, String> map = new HashMap<>();



// thread 1

map.put("x", "value");



// thread 2

String value = map.get("x");

```

Почему плохо:

- `HashMap` не thread-safe;

- нет HB;

- возможна visibility проблема и повреждение внутренней структуры при concurrent mutation.

---

## Практика руками

### Задача 1 — broken stop flag

Сделай worker с обычным `boolean stopped`.

Запусти:

- один thread крутится в loop;

- другой через секунду вызывает `stop`.

Результат:

- попробуй разные JVM flags/нагрузку;

- объясни, почему баг может не воспроизводиться стабильно;

- исправь через `volatile`;

- исправь через `AtomicBoolean`;

- исправь через `interrupt`.

---

### Задача 2 — volatile handoff

Сделай:

```java

int data;

volatile boolean ready;

```

Thread 1:

```java

data = 42;

ready = true;

```

Thread 2:

```java

if (ready) {

    assert data == 42;

}

```

Результат:

- построить HB-граф;

- объяснить transitivity;

- убрать volatile и объяснить, что поменялось.

---

### Задача 3 — monitor handoff

Сделай shared value и один общий lock.

Thread 1 пишет под lock.

Thread 2 читает под тем же lock.

Результат:

- построить HB-граф;

- заменить read lock на другой object;

- объяснить, почему гарантия исчезла.

---

### Задача 4 — start/join visibility

Перед `thread.start()` запиши значение. Внутри thread прочитай.

Потом внутри thread запиши результат и после `join()` прочитай снаружи.

Результат:

- показать start HB;

- показать join HB;

- объяснить, почему без join нельзя просто “подождать sleep”.

---

### Задача 5 — volatile counter race

Сделай `volatile int counter` и 8 threads по 1_000_000 increments.

Результат:

- expected vs actual;

- заменить на `AtomicInteger`;

- заменить на `LongAdder`;

- объяснить visibility vs atomicity.

---

### Задача 6 — unsafe publication

Создай объект с несколькими non-final fields и публикуй reference через обычное поле.

Попробуй стресс-тест.

Результат:

- объяснить, почему баг трудно поймать;

- исправить через volatile reference;

- исправить через final fields + safe publication;

- объяснить, что именно стало HB edge.

---

### Задача 7 — broken DCL

Реализуй DCL singleton без volatile.

Результат:

- объяснить, почему это broken даже если не воспроизводится;

- исправить через volatile;

- реализовать holder idiom;

- сравнить.

---

### Задача 8 — BlockingQueue handoff

Thread 1 создаёт object и кладёт в `BlockingQueue`.

Thread 2 достаёт и читает state.

Результат:

- найти memory consistency effect в API docs;

- построить HB-граф;

- сравнить с обычным `ArrayList`.

---

### Задача 9 — Future.get handoff

Отправь task в executor. Внутри task запиши result object. Получи через `Future.get`.

Результат:

- построить HB-граф submission → task → get;

- сравнить с shared field без Future.get.

---

### Задача 10 — ConcurrentHashMap per-key

Thread 1 делает `put(key, value)`.

Thread 2 делает `get(key)` после завершённого put.

Результат:

- объяснить per-key HB;

- показать, почему iteration всё равно не snapshot;

- связать с weak consistency.

---

### Задача 11 — JCStress-style thinking

Возьми litmus test:

```java

// initially x = y = 0



// Thread 1

x = 1;

r1 = y;



// Thread 2

y = 1;

r2 = x;

```

Результат:

- какие outcomes интуитивно ожидаешь;

- почему `r1=0, r2=0` возможен без synchronization;

- добавить volatile и объяснить эффект.

---

### Задача 12 — code review checklist

Составь checklist на 10 пунктов:

- где shared mutable state;

- где publication;

- где stop flags;

- где compound operations;

- где locks;

- где concurrent collections;

- где async boundaries;

- где time/sleep используется вместо sync.

Результат:

- готовый checklist для PR review.

---

## Interview questions

1. Что такое happens-before?

2. Почему happens-before — partial order?

3. Чем happens-before отличается от physical execution order?

4. Что такое program order?

5. Что такое synchronizes-with?

6. Как synchronizes-with связан с happens-before?

7. Что значит transitivity HB?

8. Какие действия создают HB через `synchronized`?

9. Что даёт volatile write→read?

10. Почему volatile write publish-ит обычные writes до него?

11. Почему volatile не делает `i++` атомарным?

12. Что даёт `Thread.start()`?

13. Что даёт `Thread.join()`?

14. Что даёт final field semantics?

15. Что такое safe publication?

16. Назови способы safe publication.

17. Что такое data race?

18. Почему data race не всегда воспроизводится?

19. Что значит correctly synchronized program?

20. Почему correctly synchronized не значит logically correct?

21. Почему `sleep` не создаёт HB?

22. Почему `yield` не создаёт HB?

23. Почему `onSpinWait` не создаёт HB?

24. Почему logging не должен использоваться как synchronization?

25. Почему обычный boolean stop flag broken?

26. Как исправить stop flag?

27. Почему разные locks для read/write не работают?

28. Как `BlockingQueue` помогает handoff?

29. Как `Future.get` помогает visibility?

30. Как `ExecutorService.submit` связан с memory consistency?

31. Какие HB guarantees даёт `ConcurrentHashMap`?

32. Почему CHM iteration не snapshot, даже если per-key get безопасен?

33. Как AtomicInteger связан с HB/volatile semantics?

34. Что такое release/acquire?

35. Чем release/acquire отличается от full lock?

36. Почему double-checked locking требует volatile?

37. Почему final fields не спасают при `this` escape?

38. Как проверить HB bug в тестах?

39. Почему unit tests плохо ловят JMM bugs?

40. Что бы ты искал в code review для HB-проблем?

---

## Follow-up вопросы с подвохом

1. Если запись произошла раньше по wall-clock, значит ли это happens-before?

2. Если один поток sleep-нул 1 секунду, увидит ли он точно запись другого?

3. Если `println` внутри loop “чинит” баг, можно ли оставить?

4. Если поле final, можно ли публиковать объект как угодно?

5. Если object immutable, нужна ли safe publication?

6. Если volatile flag true, видны ли обычные поля, записанные до этого volatile write?

7. Если volatile поле другое, создаёт ли оно HB для нужной переменной?

8. Если write и read защищены разными locks, есть ли HB?

9. Если использую `synchronized` только на write, а read без lock, есть ли гарантия?

10. Если `join()` вернулся, видны ли записи thread-а?

11. Если просто `sleep` подождал, видны ли записи thread-а?

12. Если `Future` завершился, но я не вызвал `get`, есть ли такой же handoff для моего кода?

13. Если `CompletableFuture` completed exceptionally, как это влияет на visibility?

14. Может ли отсутствие HB проявиться только после JIT warmup?

15. Почему x86 “сильная память” не является спецификацией Java?

16. Почему data race может позволять “странные” результаты, но не ломает type safety JVM?

17. Почему volatile reference не делает объект deep immutable?

18. Почему AtomicReference на mutable object не решает все visibility/atomicity проблемы?

19. Почему `LongAdder.sum()` не всегда строгий snapshot?

20. Как объяснить HB без слов “кеш процессора”?

---

## Шпаргалка на 30 секунд

- Happens-before = JMM partial order: visibility + ordering guarantee.

- HB строится из program order + synchronizes-with + transitivity.

- Unlock monitor HB subsequent lock same monitor.

- Volatile write HB subsequent volatile read same variable.

- `Thread.start()` HB actions in started thread.

- Thread actions HB successful `join()`.

- Data race = conflicting accesses not ordered by HB.

- `sleep/yield/onSpinWait/log/time` не создают HB.

- Volatile ≠ atomic compound operation.

- Safe publication нужна для передачи object reference между thread-ами.

- JUC classes дают documented memory consistency effects, но границы надо читать.

---

## Что почитать дальше

1. [JLS 17.4.5 — Happens-before Order](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.5)

   Официальная спецификация: program order, synchronizes-with, transitivity, data race definition.

2. [JLS 17.3 — Sleep and Yield](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.3)

   Важно: `sleep` и `yield` не имеют synchronization semantics.

3. [JLS 17.4.4 — Synchronization Order](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4.4)

   Unlock→lock, volatile write→read, start, join/termination detection, interrupt.

4. [JLS 17.5 — final Field Semantics](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.5)

   Почему final fields дают special guarantees и почему `this` escape опасен.

5. [Oracle Java 25 — `java.util.concurrent` package](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html)

   Смотреть memory consistency effects и конкретные классы: Executor, Future, BlockingQueue, concurrent collections.

6. [JCStress](https://openjdk.org/projects/code-tools/jcstress/)

   OpenJDK tool для concurrency/JMM litmus tests. Полезен, чтобы перестать верить обычным unit tests.

7. `Java Concurrency in Practice`, Brian Goetz — главы 3, 16.

   Must-read про visibility, publication, happens-before, safe construction.

---

## Недостающие смежные темы

- [[04_Concurrency/Java Memory Model|Java Memory Model]]

- Volatile Deep Dive

- Safe Publication

- Final Field Semantics

- Atomic Classes

- Locks and Synchronization

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- [[04_Concurrency/ConcurrentHashMap Internals|ConcurrentHashMap Internals]]

- BlockingQueue

- JCStress

- Double Checked Locking

- Visibility vs Atomicity vs Ordering

---

## Критерии закрытия темы

- [ ] Могу объяснить happens-before за 60 секунд.

- [ ] Могу отличить HB от physical execution order.

- [ ] Могу назвать основные HB edges.

- [ ] Могу объяснить transitivity.

- [ ] Могу объяснить volatile write→read.

- [ ] Могу объяснить monitor unlock→lock.

- [ ] Могу объяснить start/join guarantees.

- [ ] Могу объяснить data race.

- [ ] Могу объяснить safe publication.

- [ ] Могу объяснить, почему sleep/yield/log не работают.

- [ ] Могу объяснить visibility vs atomicity.

- [ ] Могу построить HB-граф для producer/consumer handoff.

- [ ] Могу выполнить hands-on задачи 1, 2, 4, 5, 8, 9.

- [ ] Могу ответить на 30+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| HB model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Volatile/synchronized HB | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| start/join/final fields | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Safe publication | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Data race diagnosis | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production code review | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[04_Concurrency/Concurrency Master Map|Concurrency Master Map]]

- [[04_Concurrency/Java Memory Model|Java Memory Model]]

- Volatile Deep Dive

- Safe Publication

- Final Field Semantics

- Atomic Classes

- Locks and Synchronization

- [[04_Concurrency/ExecutorService|ExecutorService]]

- [[04_Concurrency/CompletableFuture|CompletableFuture]]

- [[04_Concurrency/ConcurrentHashMap Internals|ConcurrentHashMap Internals]]

- BlockingQueue

- JCStress

- Double Checked Locking
