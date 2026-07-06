---
type: skill
area: Java Core
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - java-core
related:
---

# Functional Interfaces — Predicate / Consumer / Supplier / Function

> Формат: **без готовых решений к вопросам**.

> Цель: научиться не просто помнить названия `Predicate`, `Function`, `Consumer`, `Supplier`, а уверенно выбирать правильный function shape, читать stream-pipeline, проектировать API и не тащить side effects туда, где ожидается pure transformation.

---

## TL;DR

Functional interface — это интерфейс с одним абстрактным методом, который Java может использовать как target type для lambda expression или method reference. `Predicate` отвечает на вопрос “подходит или нет?”, `Function` преобразует значение, `Consumer` выполняет действие с side effect, `Supplier` лениво поставляет значение, а `UnaryOperator`/`BinaryOperator` — частные случаи функций, где вход и выход одного типа.

---

## Mental model

Представь production pipeline обработки заказа как конвейер с разными типами станций:

- `Predicate<Order>` — турникет: пропускает заказ дальше или отсекает.

- `Function<Order, Invoice>` — трансформатор: превращает заказ в другой объект.

- `Consumer<Order>` — исполнитель действия: отправляет лог, метрику, email, audit event.

- `Supplier<Token>` — склад/генератор: по запросу выдаёт значение, не принимая вход.

- `UnaryOperator<Order>` — настройщик: берёт заказ и возвращает изменённую/новую версию заказа.

- `BinaryOperator<BigDecimal>` — агрегатор: берёт два значения одного типа и сводит в одно.

Где метафора ломается: в Java lambda не обязана быть pure function. Даже если тип выглядит как “функция”, внутри может быть HTTP call, запись в БД, изменение внешней коллекции или захват mutable state. Senior должен видеть не только сигнатуру, но и **семантику побочных эффектов**.

---

## Как это работает внутри

### 1. Functional interface — это target type

Lambda сама по себе не имеет “самостоятельного” типа. Она получает тип из контекста:

```java

Predicate<String> nonBlank = s -> !s.isBlank();

Function<String, Integer> length = String::length;

Consumer<String> printer = System.out::println;

Supplier<Long> now = System::currentTimeMillis;

```

Без target type компилятор не понимает, к какому интерфейсу адаптировать lambda.

Проверь сам:

```java

// Что здесь не скомпилируется и почему?

var x = s -> s.length();

```

---

### 2. `@FunctionalInterface` — защита намерения, а не магия

Интерфейс считается функциональным, если у него ровно один abstract method. Аннотация `@FunctionalInterface` не делает интерфейс функциональным сама по себе, но заставляет компилятор ругаться, если ты случайно добавил второй abstract method.

Важно:

- `default` methods не считаются abstract;

- `static` methods не считаются abstract;

- методы, совпадающие с public-методами `Object`, обычно не ломают functional interface;

- custom functional interfaces нужны, когда стандартные `java.util.function` теряют смысловую читаемость.

---

### 3. Базовые function shapes

| Интерфейс | Сигнатура | Смысл |

|---|---|---|

| `Predicate<T>` | `T -> boolean` | проверить условие |

| `Function<T, R>` | `T -> R` | преобразовать |

| `Consumer<T>` | `T -> void` | выполнить действие / side effect |

| `Supplier<T>` | `() -> T` | лениво получить значение |

| `UnaryOperator<T>` | `T -> T` | преобразовать значение в значение того же типа |

| `BinaryOperator<T>` | `(T, T) -> T` | объединить два значения одного типа |

---

### 4. `Predicate<T>`

Используется для фильтрации и правил:

```java

Predicate<String> isValidEmail = email -> email.contains("@");

```

Композиция:

- `and`

- `or`

- `negate`

- `Predicate.not(...)`

Senior-нюанс: `and` и `or` short-circuit — второй predicate может не выполниться. Если второй predicate имеет side effect, поведение будет зависеть от результата первого.

---

### 5. `Function<T, R>`

Используется для преобразования одного типа в другой:

```java

Function<String, Integer> parse = Integer::parseInt;

```

Композиция:

- `compose` — сначала before, потом текущая функция;

- `andThen` — сначала текущая функция, потом after;

- `identity` — возвращает вход без изменений.

Senior-нюанс: при длинных chain-ах `andThen/compose` легко потерять читаемость, типы и место, где вылетает exception.

---

### 6. `Consumer<T>`

Используется для действия без возвращаемого результата:

```java

Consumer<String> audit = value -> System.out.println("AUDIT " + value);

```

Consumer — единственный из базовых, где side effect ожидаем по смыслу. Но это не значит, что side effects можно бездумно пихать в Stream API.

Опасные места:

- `peek(...)` для бизнес-логики;

- изменение внешней коллекции внутри `forEach`;

- `parallelStream().forEach(...)` с non-thread-safe side effects;

- HTTP/DB calls внутри consumer в pipeline.

---

### 7. `Supplier<T>`

Используется для lazy computation / deferred execution:

```java

Supplier<String> tokenSupplier = () -> "token-" + System.nanoTime();

```

Критично понимать: Supplier **не обязан** возвращать новый объект каждый раз. Он может возвращать одно и то же значение, новое значение, cached value или результат expensive call.

Частые production-кейсы:

- `orElseGet(...)` в `Optional`;

- lazy fallback;

- factory;

- retry/backoff;

- deferred logging/message construction;

- генерация trace/correlation id.

---

### 8. `UnaryOperator<T>` и `BinaryOperator<T>`

`UnaryOperator<T>` = `Function<T, T>`

`BinaryOperator<T>` = `BiFunction<T, T, T>`

Используй их, когда вход и выход одного типа. Так код читабельнее:

```java

UnaryOperator<String> normalize = String::trim;

BinaryOperator<Integer> max = Integer::max;

```

Production-кейсы:

- нормализация DTO;

- discount calculation;

- merge function в `Collectors.toMap`;

- reduce operation;

- update function для immutable object.

---

### 9. Primitive specializations

Чтобы не плодить boxing/unboxing, есть:

- `IntPredicate`

- `IntFunction`

- `IntConsumer`

- `IntSupplier`

- `IntUnaryOperator`

- `IntBinaryOperator`

- `ToIntFunction<T>`

- `ObjIntConsumer<T>`

Senior должен понимать, что `Function<Integer, Integer>` в hot path может быть хуже, чем `IntUnaryOperator`, потому что создаёт boxing pressure.

---

### 10. Lambda, method reference и captured variables

Lambda может захватывать только effectively final переменные:

```java

int threshold = 10;

Predicate<Integer> greater = x -> x > threshold;

```

Но если захватить mutable object, объект можно менять:

```java

var list = new java.util.ArrayList<String>();

Consumer<String> add = list::add;

```

Senior-нюанс: effectively final защищает ссылку, а не внутреннее состояние объекта.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Что такое functional interface.

2. Почему lambda требует target type.

3. Назови 4 базовые формы: `Predicate`, `Function`, `Consumer`, `Supplier`.

4. Объясни, чем `Consumer` принципиально отличается от `Function`.

5. Объясни `UnaryOperator` и `BinaryOperator` как частные случаи.

6. Назови production-риски: side effects, parallel streams, boxing, checked exceptions, читаемость pipeline.

7. Когда писать custom functional interface вместо стандартного.

8. Когда functional style лучше заменить обычным классом/методом.

---

## Production case

Сценарий для самостоятельного разбора:

> После оптимизации кода команда заменила обычный цикл на `parallelStream()`. Внутри pipeline был `forEach(order -> auditEvents.add(...))`, где `auditEvents` — обычный `ArrayList`. На нагрузке часть audit-событий пропадала, иногда появлялся `ArrayIndexOutOfBoundsException`, иногда всё работало.

Разбери сам:

1. Почему локально могло не воспроизводиться?

2. Почему проблема не в `Consumer` как интерфейсе, а в side effect?

3. Почему `ArrayList` ломается в parallel execution?

4. Где в коде нарушена thread-safety?

5. Как переписать без shared mutable state?

6. Какой тест воспроизведёт проблему?

7. Какие метрики/логи помогли бы заметить потерю audit-событий?

8. Что добавить в code review checklist?

9. Когда `parallelStream` вообще уместен?

10. Как бы ты объяснил incident на postmortem?

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Function shape — это часть дизайна API**

   `Predicate<T>` и `Function<T, Boolean>` технически похожи, но семантически разные. Senior выбирает тип так, чтобы API читался сам.

2. **Consumer = side effects**

   Если в pipeline появляется `Consumer`, нужно сразу спросить: где side effect, потокобезопасен ли он, идемпотентен ли он, что будет при retry/parallel execution.

3. **Lambda не делает код автоматически “функциональным”**

   Lambda с записью в БД, HTTP call или mutation внешнего состояния — это обычный imperative side effect в красивой обёртке.

4. **Checked exceptions плохо сочетаются со стандартными functional interfaces**

   `Function<T,R>` не позволяет бросать checked exception без обёртки. Нужно понимать варианты: wrapper, custom interface, вынесение IO до/после pipeline.

5. **Primitive specialization matters in hot paths**

   `Function<Integer, Integer>` может создавать boxing overhead. В high-throughput коде иногда нужен `IntUnaryOperator`.

6. **Композиция может ухудшить observability**

   В цепочке `f.andThen(g).andThen(h)` сложнее понять, где именно упало, если нет именованных шагов, логирования и нормальных ошибок.

---

## Типичные ошибки и антипаттерны

### 1. `Function<T, Boolean>` вместо `Predicate<T>`

```java

import java.util.function.Function;



class Example {

    Function<String, Boolean> isValid = value -> value != null && !value.isBlank();

}

```

Почему плохо:

- теряется семантика проверки;

- хуже читается в API;

- нельзя удобно использовать `and/or/negate`;

- появляется wrapper `Boolean`, а не primitive `boolean`.

---

### 2. Business side effect внутри `peek`

```java

orders.stream()

    .peek(order -> order.setStatus("PROCESSED"))

    .filter(order -> order.amount() > 0)

    .toList();

```

Почему плохо:

- `peek` обычно ожидается как debugging/inspection step;

- mutation внутри pipeline ухудшает читаемость;

- при изменении terminal operation поведение может стать неочевидным;

- при parallel stream появляются дополнительные риски.

---

### 3. Shared mutable state в `forEach`

```java

import java.util.ArrayList;

import java.util.List;



class Example {

    List<String> collect(List<String> input) {

        List<String> result = new ArrayList<>();



        input.parallelStream()

            .forEach(value -> result.add(value.toUpperCase()));



        return result;

    }

}

```

Почему плохо:

- `ArrayList` не thread-safe;

- порядок не гарантирован;

- возможна потеря данных или race condition;

- правильнее использовать `map(...).toList()` или collector.

---

### 4. Supplier с неожиданно дорогим вызовом

```java

import java.util.function.Supplier;



class TokenService {

    String getToken(Supplier<String> tokenSupplier) {

        return tokenSupplier.get();

    }

}

```

Антипаттерн не в коде, а в контракте: если `Supplier` может ходить в сеть/БД, API должен явно это обозначать в названии, документации или типе. Иначе caller думает, что это дешёвый lazy getter.

---

### 5. Lambda с проглоченным checked exception

```java

import java.nio.file.Files;

import java.nio.file.Path;

import java.util.List;



class Example {

    List<String> readAll(List<Path> paths) {

        return paths.stream()

            .map(path -> {

                try {

                    return Files.readString(path);

                } catch (Exception e) {

                    return "";

                }

            })

            .toList();

    }

}

```

Почему плохо:

- теряется причина ошибки;

- downstream получает пустую строку как “валидный” результат;

- observability ломается;

- incident будет выглядеть как data quality bug, а не IO failure.

---

## Практика руками

### Задача 1 — function shape classifier

Сделай мини-проект/класс, где для 20 примеров нужно выбрать правильный interface:

- validation rule;

- DTO → entity;

- entity → DTO;

- audit log;

- lazy token generator;

- normalize string;

- merge two discounts;

- retry condition;

- cache key builder;

- fallback value;

- side-effect notification;

- exception mapper.

Результат:

- таблица: case → chosen interface → почему;

- 3 случая, где выбор спорный.

---

### Задача 2 — переписать грязный Stream pipeline

Дан pipeline с `peek`, mutation, `forEach`, shared mutable collection. Перепиши его так, чтобы:

- transformation была через `map`;

- filtering через `Predicate`;

- side effect был вынесен отдельно;

- результат собирался collector-ом;

- код читался без комментариев.

Результат:

- было/стало;

- где исчез side effect;

- почему стало безопаснее.

---

### Задача 3 — compose vs andThen

Сделай 3 функции:

- parse string to int;

- validate number;

- format result.

Собери цепочку через `compose` и через `andThen`.

Результат:

- объясни порядок выполнения;

- покажи, где удобнее читать;

- добавь intentional exception и проверь stack trace.

---

### Задача 4 — primitive specializations benchmark-light

Без JMH, просто как лабораторка:

1. Создай 10_000_000 чисел.

2. Прогони обработку через `Function<Integer, Integer>`.

3. Прогони через `IntUnaryOperator`.

4. Замерь грубо через `System.nanoTime`.

5. Посмотри GC logs при желании.

Результат:

- не делай строгие выводы по microbenchmark;

- зафиксируй boxing/unboxing как гипотезу;

- отдельно напиши, почему для настоящего benchmark нужен JMH.

---

### Задача 5 — exception handling strategy

Сделай 3 варианта обработки checked exception в pipeline:

1. wrap в `RuntimeException`;

2. custom `ThrowingFunction`;

3. вынести IO до stream.

Результат:

- таблица trade-offs;

- какой вариант выберешь в production и почему;

- как это будет логироваться.

---

### Задача 6 — custom functional interface

Создай custom interface:

```java

@FunctionalInterface

interface OrderRule {

    boolean isSatisfiedBy(Order order);

}

```

Сравни с:

```java

Predicate<Order>

```

Результат:

- где custom interface лучше;

- где стандартный `Predicate` лучше;

- как название влияет на domain readability.

---

## Interview questions

1. Что такое functional interface?

2. Почему lambda expression в Java требует target type?

3. Чем `Predicate<T>` отличается от `Function<T, Boolean>`?

4. Чем `Function<T, R>` отличается от `UnaryOperator<T>`?

5. Чем `BiFunction<T, U, R>` отличается от `BinaryOperator<T>`?

6. Почему `Consumer<T>` почти всегда означает side effect?

7. Когда `Supplier<T>` может быть опасен в production API?

8. Что такое effectively final variable в lambda?

9. Почему mutation внешней коллекции внутри stream pipeline — плохая идея?

10. Чем `compose` отличается от `andThen`?

11. Что произойдёт, если `Predicate.and(...)` получает второй predicate с side effect?

12. Почему checked exceptions неудобны в standard functional interfaces?

13. Когда стоит делать custom functional interface вместо `Predicate`/`Function`?

14. Почему `parallelStream().forEach(...)` с `ArrayList::add` может ломаться?

15. Что такое primitive specializations и когда они реально нужны?

16. Почему lambda не всегда улучшает читаемость?

17. Как бы ты спроектировал validation API: через `Predicate`, custom rule interface или Strategy object?

18. Чем method reference лучше/хуже lambda?

19. Что будет с stack trace при глубокой композиции функций?

20. Какие риски у long functional pipeline в production-debugging?

---

## Follow-up вопросы с подвохом

1. Можно ли считать `Consumer<T>` нарушением functional programming? Обоснуй.

2. Почему `Supplier<T>` не гарантирует новый объект на каждый вызов?

3. Можно ли использовать `Predicate<T>` для операции, которая пишет audit log и возвращает boolean?

4. Почему `Predicate.not(String::isBlank)` появился как удобный API, а не как новая концепция?

5. Если lambda захватывает `final List`, можно ли менять содержимое списка внутри lambda?

6. Почему `Stream.peek()` может не выполниться, если нет terminal operation?

7. Почему `forEach` в stream обычно хуже, чем `map/filter/collect`, если нужно получить результат?

8. Чем domain-specific interface повышает качество архитектуры, если технически можно использовать `Function`?

9. Почему `Function.identity()` часто встречается в collectors?

10. Как бы ты логировал ошибку внутри composed function chain так, чтобы не потерять контекст?

---

## Шпаргалка на 30 секунд

- Functional interface = один abstract method; lambda/method reference адаптируются к target type.

- `Predicate<T>` = `T -> boolean`; `Function<T,R>` = `T -> R`; `Consumer<T>` = `T -> void`; `Supplier<T>` = `() -> T`.

- `UnaryOperator<T>` = `T -> T`; `BinaryOperator<T>` = `(T,T) -> T`.

- `Consumer` почти всегда означает side effect; в stream/parallel stream это источник багов.

- `compose` и `andThen` отличаются порядком выполнения.

- Для hot path смотри primitive specializations: `IntPredicate`, `IntUnaryOperator`, `ToIntFunction`.

- Custom functional interface нужен, когда стандартный тип убивает domain readability.

---

## Что почитать дальше

1. [Oracle Java 21 — Package `java.util.function`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/package-summary.html)

   Основная карта всех стандартных functional interfaces и naming convention.

2. [Oracle Java 21 — `@FunctionalInterface`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/FunctionalInterface.html)

   Что компилятор реально проверяет и почему default/static methods не ломают functional interface.

3. [Oracle Java 21 — `Predicate`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Predicate.html)

   `test`, `and`, `or`, `negate`, `not`, short-circuit behavior.

4. [Oracle Java 21 — `Function`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Function.html)

   `apply`, `compose`, `andThen`, `identity` — обязательно руками проверить порядок.

5. [Oracle Java Tutorial — Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)

   Базовый tutorial, полезен для target type, method references и captured variables.

6. `Effective Java`, Joshua Bloch — items про lambdas/streams/method references.

   Читать не как справочник, а как набор правил читабельного API-дизайна.

---

## Недостающие смежные темы

- Lambda Expressions — target typing, captured variables, method references.

- [[03_Java_Core/Stream API Collectors Parallelism|Stream API]] — где functional interfaces используются практически каждый день.

- Method References — когда `Class::method` читабельнее lambda, а когда хуже.

- [[03_Java_Core/Optional Null Semantics|Optional]] — `Supplier` в `orElseGet`, отличие от eager `orElse`.

- [[03_Java_Core/Stream API Collectors Parallelism|Collectors]] — `Function.identity`, merge functions, grouping.

- [[03_Java_Core/Exceptions Deep Dive#Exceptions в lambdas и streams|Checked Exceptions in Lambdas]] — отдельная боль production-кода.

- Parallel Streams — side effects, ordering, ForkJoinPool, thread-safety.

- Strategy Pattern vs Functional Interface — когда lambda достаточно, а когда нужен объект/класс.

- Primitive Functional Interfaces — boxing, hot path, performance.

---

## Критерии закрытия темы

- [ ] Могу за 60 секунд объяснить functional interface.

- [ ] Могу отличить `Predicate`, `Function`, `Consumer`, `Supplier` без заучивания.

- [ ] Могу объяснить `UnaryOperator` и `BinaryOperator`.

- [ ] Могу объяснить target type для lambda.

- [ ] Могу объяснить effectively final.

- [ ] Могу объяснить, почему `Consumer` = потенциальный side effect.

- [ ] Могу найти side effect в stream pipeline.

- [ ] Могу переписать `forEach + external list` на collector.

- [ ] Могу объяснить `compose` vs `andThen`.

- [ ] Могу объяснить checked exception problem.

- [ ] Могу выбрать custom functional interface для domain API.

- [ ] Могу ответить на 15+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Различаю function shapes | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Понимаю target type | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Вижу side effects | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Могу проектировать API | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Умею чинить stream pipeline | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[03_Java_Core/Java Core Master Map|Java Core Master Map]]

- Lambda Expressions

- [[03_Java_Core/Stream API Collectors Parallelism|Stream API]]

- Method References

- [[03_Java_Core/Optional Null Semantics|Optional]]

- [[03_Java_Core/Stream API Collectors Parallelism|Collectors]]

- Parallel Streams

- Strategy Pattern vs Functional Interface

- [[03_Java_Core/Exceptions Deep Dive#Exceptions в lambdas и streams|Checked Exceptions in Lambdas]]
