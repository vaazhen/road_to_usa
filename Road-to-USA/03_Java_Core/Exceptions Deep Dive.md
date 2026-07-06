---
type: skill
area: Java Core
level: senior
status: active
priority: P0
updated: 2026-07-05
last_verified: 2026-07-05
versions: Java 21–25
related:
  - "[[03_Java_Core/IO NIO|IO NIO]]"
  - "[[03_Java_Core/Optional Null Semantics|Optional Null Semantics]]"
  - "[[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]"
---

# Exceptions Deep Dive

## TL;DR

Exception design — часть API и failure architecture. Senior различает recoverable condition, programmer error, transient infrastructure failure, cancellation и fatal JVM error; сохраняет cause, не теряет suppressed exceptions, не ловит слишком широко, переводит low-level exception на boundary и не использует exceptions как normal control flow в hot path.

Checked vs unchecked — не религия. Выбор зависит от того, должен ли caller реально и локально обработать condition, насколько stable abstraction и не приведёт ли signature к бессмысленному catch/rethrow.

---

## Throwable hierarchy

```text
Throwable
├─ Error
│  ├─ OutOfMemoryError
│  └─ StackOverflowError
└─ Exception
   ├─ RuntimeException
   └─ checked exceptions
```

Обычно application code не ловит `Error` для «продолжить работу». `catch (Throwable)` перехватывает также errors и interrupt/cancellation-related failures через wrapping paths, поэтому почти всегда слишком широк.

---

## Checked vs unchecked как design decision

### Checked полезен, когда

- condition ожидаема и recoverable;
- caller может предпринять meaningful action;
- failure является частью contract;
- API boundary достаточно стабильна.

### Unchecked полезен, когда

- violation programming/invariant;
- caller обычно не может восстановиться локально;
- exception переводится на higher boundary;
- checked signature привела бы к boilerplate and wrapping everywhere.

Плохой критерий: «все infrastructure exceptions checked» или «все exceptions runtime».

В Spring ecosystem many persistence/transaction failures переводятся в unchecked hierarchy, чтобы service layer не зависел от vendor checked exceptions и transaction rollback semantics были предсказуемее. Но domain-level recoverable result может быть explicit type, а не exception.

---

## Exception translation

Low-level details не должны протекать через layers:

```java
try {
    return jdbcTemplate.queryForObject(sql, mapper, id);
} catch (DataAccessException e) {
    throw new OrderLoadException("Cannot load order " + id, e);
}
```

Требования:

- сохранить original cause;
- добавить context, но не secrets/PII;
- не дублировать logging на каждом layer;
- не превращать все failures в один meaningless `ServiceException`;
- сохранить retryability/classification.

Boundary translation: SQL/network/framework exception → application/domain/integration failure semantics.

---

## Cause и suppressed exceptions

Cause описывает causal chain: одна exception возникла из-за другой.

Suppressed exception — sibling failure, обычно close failure в `try-with-resources`, когда primary failure уже выбрана.

```java
try (Resource resource = open()) {
    resource.process(); // primary exception
} // close exception becomes suppressed
```

При manual wrapping нельзя терять cause:

```java
throw new ImportException("Import failed", e);
```

При custom cleanup важно не затереть primary exception exception из `finally`. `try-with-resources` корректно моделирует это автоматически.

---

## try-with-resources ownership

Resource закрывается в reverse order declaration:

```java
try (InputStream in = Files.newInputStream(path);
     BufferedInputStream buffered = new BufferedInputStream(in)) {
    return buffered.readAllBytes();
}
```

Ownership rule:

- кто открыл resource, тот обычно отвечает за close;
- method, возвращающий lazy resource-backed stream, должен явно передать ownership caller;
- wrapper close часто закрывает underlying resource, но contract нужно проверять.

---

## Interrupt handling

`InterruptedException` — cooperative cancellation signal. Нельзя swallow:

```java
try {
    queue.take();
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    throw new TaskCancelledException("Interrupted", e);
}
```

Если method может пробросить checked `InterruptedException`, часто лучше это сделать. Если переводит в unchecked, interrupt flag обычно восстанавливается, чтобы higher layers увидели cancellation.

`catch (Exception)` с логом и продолжением может сломать shutdown, cancellation и thread-pool behavior.

---

## Multi-catch и hierarchy

```java
catch (IOException | SQLException e) { ... }
```

Подходит при одинаковой policy. Нельзя объединять exceptions, если retryability, status code или compensation различаются.

Порядок catch — от specific к general. Dead catch обнаруживается compiler.

---

## Exceptions в lambdas и streams

Functional interfaces стандартной библиотеки обычно не объявляют checked exceptions. Варианты:

- обработать внутри lambda;
- вынести method с translation;
- создать throwing functional abstraction;
- уйти от stream к обычному loop для ясной error policy;
- aggregate failures explicit result type.

Плохой generic sneaky-throw wrapper скрывает contract и делает failure менее видимой.

```java
for (Path file : files) {
    try {
        importOne(file);
    } catch (IOException e) {
        failures.add(new ImportFailure(file, e));
    }
}
```

Loop часто лучше stream, когда нужны per-item retry, diagnostics, partial success и cancellation.

---

## Logging policy

Не логировать одну exception на каждом layer. Иначе один incident создаёт 5 identical stack traces.

Обычно:

- low-level layer добавляет context через wrapping, не logs;
- boundary, где failure принимается окончательно, логирует один раз;
- expected business rejections могут быть metric/audit без error stack;
- user-facing message отделён от internal exception message;
- correlation/trace ID добавляется structured context.

Не использовать `printStackTrace` в production.

---

## Stack trace cost

Создание exception обычно захватывает stack trace, что дорого относительно обычной branch. Не использовать exceptions для expected hot-path flow:

```java
try {
    return Integer.parseInt(value);
} catch (NumberFormatException e) {
    return defaultValue;
}
```

Для occasional invalid external input это нормально; для миллионов expected misses — нужно изменить parsing/validation design и измерить.

Не отключать stack trace ради «оптимизации» без profile: потеря diagnostics может стоить дороже.

---

## Retry classification

Не все exceptions retryable.

| Category | Пример | Policy |
|---|---|---|
| validation | invalid request | no retry |
| not found | missing entity | usually no retry |
| conflict | optimistic lock | conditional retry |
| timeout | downstream uncertain | retry only with idempotency/budget |
| connection reset | transient possible | bounded retry |
| authentication | invalid credentials | no blind retry |
| rate limit | 429 | respect backoff/retry-after |
| programmer bug | NPE invariant | fix, not retry |

Exception type alone может быть недостаточен; важны operation semantics, idempotency и outcome uncertainty.

---

## Senior answer — 30–60 секунд

> Exception hierarchy и translation я проектирую как часть API. Checked exception оставляю, если caller действительно может обработать recoverable condition; unchecked использую для invariant/programming failures или translation на stable boundary. Всегда сохраняю cause, различаю cause и suppressed exception, resources закрываю try-with-resources. Не ловлю `Throwable`, не swallow-ю `InterruptedException`, не логирую одну exception на каждом layer и не использую exceptions как expected hot-path flow. Retry решается по semantics и idempotency, а не по слову Timeout в class name.

---

## Production cases

### Swallowed interrupt

Worker ловил `Exception` и продолжал loop. Deployment shutdown зависал. Исправление — отдельная interrupt policy, restore flag/propagate, тест cancellation.

### Потерянная cause

`throw new ServiceException(e.getMessage())` уничтожил stack/cause. Диагностика остановилась на service layer. Исправление — constructor with cause и contextual message.

### Duplicate logs

Repository, service, controller и global handler логировали один stack. Alert volume вырос в 4 раза. Исправление — single logging boundary и structured context.

---

## Практика

- [ ] Написать try-with-resources, где body и close бросают exceptions, изучить suppressed.
- [ ] Перевести SQLException в application exception без потери cause.
- [ ] Воспроизвести swallowed interrupt и корректный shutdown.
- [ ] Спроектировать error taxonomy для HTTP client.
- [ ] Переписать stream import на loop с partial failures.
- [ ] Определить logging boundary в layered application.

---

## Interview questions

1. Когда checked exception оправдана?
2. Когда unchecked лучше?
3. Почему catch `Throwable` опасен?
4. Чем Error отличается от Exception practically?
5. Что такое exception translation?
6. Почему важно сохранять cause?
7. Чем cause отличается от suppressed exception?
8. Как try-with-resources выбирает primary failure?
9. В каком порядке закрываются resources?
10. Кто должен владеть lifecycle resource?
11. Как корректно обработать `InterruptedException`?
12. Почему catch-and-log-and-continue опасен?
13. Где логировать exception в layered app?
14. Почему duplicate logging вреден?
15. Почему exceptions дороги?
16. Когда exception как control flow допустима?
17. Как работать с checked exceptions в streams?
18. Почему sneaky throw ухудшает API?
19. Как определить retryable failure?
20. Почему timeout retry может создать duplicate operation?
21. Что должен содержать custom exception?
22. Нужно ли включать entity payload в exception message?
23. Когда result type лучше exception?
24. Как transaction rollback связан с exception type?
25. Как тестировать exception contract?

---

## Официальные источники

- [Throwable — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html)
- [Java Language Specification — Exceptions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html)
- [AutoCloseable — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/AutoCloseable.html)
- [InterruptedException — Java SE 25 API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/InterruptedException.html)

## Критерии закрытия темы

- [ ] Сохраняю cause и объясняю suppressed.
- [ ] Корректно обрабатываю interrupt.
- [ ] Проектирую translation/logging boundary.
- [ ] Классифицирую retry по semantics.
- [ ] Отвечаю минимум на 20 из 25 вопросов с score ≥ 4.
