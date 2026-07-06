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

# Generics Deep Dive — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: перестать воспринимать generics как “уголочки `<T>`”, а начать видеть type safety, type erasure, variance, API-дизайн, heap pollution и реальные production-ловушки.

---

## TL;DR

Generics в Java дают compile-time type safety, но почти полностью стираются во время выполнения через **type erasure**. Senior должен уверенно объяснять `T`, bounds, wildcards, PECS, raw types, heap pollution, bridge methods, reifiable/non-reifiable types и почему `List<String>` — не `List<Object>`.

---

## Mental model

Представь склад с коробками. На этапе приёмки компилятор наклеивает на коробки ярлыки: `List<String>`, `List<Integer>`, `Repository<User>`. Пока коробки проходят через compile-time контроль, система знает, что в какую коробку можно класть.

Но когда коробки попали в runtime, большинство ярлыков сняли: осталась просто `List`. JVM не хранит полноценную информацию `List<String>` как отдельный runtime-тип. Поэтому Java может защитить тебя на этапе компиляции, но не всегда может проверить generic-тип в runtime.

Где метафора ломается: не все ярлыки исчезают одинаково. Например, `String[]` знает свой компонентный тип в runtime, а `List<String>` — нет. Это и создаёт разницу между arrays и generics.

---

## Как это работает внутри

### 1. Generics работают в основном на compile-time

Generics нужны, чтобы компилятор мог:

- запретить положить `Integer` в `List<String>`;

- убрать ручные cast-ы;

- вывести типы в generic methods;

- проверять bounds;

- подсказывать корректные API-контракты.

Пример:

```java

import java.util.ArrayList;

import java.util.List;



class Example {

    void run() {

        List<String> names = new ArrayList<>();

        names.add("Max");

        String first = names.get(0); // cast не нужен в исходном коде

    }

}

```

После type erasure компилятор фактически работает с raw `List`, а нужные cast-ы вставляет сам.

---

### 2. Type erasure

`Type erasure` — механизм, из-за которого generic-параметры в основном исчезают после компиляции.

Пример:

```java

class Box<T> {

    private T value;



    T get() {

        return value;

    }



    void set(T value) {

        this.value = value;

    }

}

```

После erasure `T` станет `Object`, если нет upper bound.

Если есть bound:

```java

class NumberBox<T extends Number> {

    T value;

}

```

то `T` стирается до `Number`.

Проверь руками через:

```bash

javap -c -p Box.class

javap -c -p NumberBox.class

```

---

### 3. Invariance: почему `List<String>` не является `List<Object>`

В Java generics инвариантны.

Это не скомпилируется:

```java

import java.util.List;



class Example {

    void run(List<String> strings) {

        // List<Object> objects = strings; // нельзя

    }

}

```

Почему: если бы `List<String>` можно было присвоить в `List<Object>`, туда можно было бы добавить `Integer`, и исходный `List<String>` стал бы содержать не-String.

---

### 4. Wildcards: `? extends` и `? super`

Wildcards нужны, когда API должен быть гибким по подтипам/супертипам.

```java

import java.util.List;



class Example {

    double sum(List<? extends Number> numbers) {

        double result = 0;

        for (Number n : numbers) {

            result += n.doubleValue();

        }

        return result;

    }

}

```

`? extends Number` означает: “список какого-то неизвестного подтипа Number”. Из него безопасно читать как `Number`, но нельзя безопасно добавлять конкретный `Integer`/`Double`, потому что фактический список может быть `List<Double>` или `List<BigDecimal>`.

`? super Integer` означает: “список какого-то неизвестного супертипа Integer”. Туда безопасно класть `Integer`, но читать можно только как `Object`.

---

### 5. PECS

PECS = Producer Extends, Consumer Super.

- Если структура **производит** значения для тебя → `? extends T`.

- Если структура **потребляет** значения от тебя → `? super T`.

Классический mental shortcut:

```java

void copy(List<? extends T> src, List<? super T> dst)

```

`src` отдаёт элементы — extends.

`dst` принимает элементы — super.

---

### 6. Generic methods

Generic parameter может быть не у класса, а у метода:

```java

class Example {

    static <T> T first(java.util.List<T> items) {

        return items.get(0);

    }

}

```

Senior-нюанс: не надо делать generic method, если тип можно выразить проще. Generic API должен решать проблему type-safety, а не выглядеть “умно”.

---

### 7. Bounds

Upper bound:

```java

class Repository<T extends Entity> {

}

```

Multiple bounds:

```java

class Processor<T extends Entity & Validatable & Auditable> {

}

```

Правило: class-bound должен идти первым, interfaces после него.

---

### 8. Raw types

Raw type — использование generic-класса без параметра типа:

```java

import java.util.ArrayList;

import java.util.List;



class Example {

    void run() {

        List raw = new ArrayList();

        raw.add("text");

        raw.add(123);

    }

}

```

Raw types отключают часть type-safety и часто приводят к `ClassCastException` не там, где реально внесли ошибку.

---

### 9. Heap pollution

Heap pollution — ситуация, когда переменная параметризованного типа указывает на объект, который не соответствует этому параметризованному типу.

Пример возникает через:

- raw types;

- unchecked casts;

- varargs с generic types;

- reflection;

- небезопасные framework-boundary места.

---

### 10. Reifiable и non-reifiable types

`Reifiable type` — тип, информация о котором доступна в runtime.

Примеры reifiable:

- `String`

- `int`

- `String[]`

- raw `List`

- `List<?>`

Примеры non-reifiable:

- `List<String>`

- `Map<String, Integer>`

- `T`

Из-за этого нельзя:

```java

// new T();

// new List<String>[10];

// if (obj instanceof List<String>) {}

```

---

### 11. Arrays vs Generics

Arrays в Java covariant и reified:

```java

Object[] arr = new String[1];

// arr[0] = 123; // runtime ArrayStoreException

```

Generics invariant и erased:

```java

// List<Object> list = new ArrayList<String>(); // compile-time error

```

Arrays проверяют тип в runtime. Generics стараются ловить ошибки в compile-time.

---

### 12. Bridge methods

Из-за erasure компилятор иногда генерирует synthetic bridge methods, чтобы сохранить polymorphism после стирания типов.

Проверь руками:

```java

class Node<T> {

    T value;



    void set(T value) {

        this.value = value;

    }

}



class StringNode extends Node<String> {

    @Override

    void set(String value) {

        this.value = value;

    }

}

```

Скомпилируй и посмотри:

```bash

javap -c -p StringNode.class

```

Ищи synthetic bridge method.

---

### 13. Type token / TypeReference

Из-за erasure frameworks не всегда могут узнать `List<User>` в runtime.

Поэтому появляются подходы:

```java

new TypeReference<List<User>>() {}

```

или:

```java

Class<User> type

```

`Class<T>` хорошо работает для простых типов, но не хранит `List<User>` полностью. Для nested generic types нужен `Type`, `ParameterizedType`, `TypeReference` или аналогичный механизм framework-а.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Что дают generics на compile-time.

2. Что такое type erasure.

3. Почему `List<String>` и `List<Integer>` в runtime не являются разными классами.

4. Почему `List<String>` не является `List<Object>`.

5. Объясни PECS через producer/consumer.

6. Назови опасные зоны: raw types, unchecked casts, heap pollution, generic arrays, varargs, reflection/framework boundaries.

7. Объясни, когда нужен custom generic API, а когда generics усложняют код.

8. Назови production-пример: JSON deserialization `List<User>`, cache wrapper, generic repository, event envelope.

---

## Production case

Сценарий для самостоятельного разбора:

> В сервисе был generic cache wrapper: `Cache<String, Object>`. Разные части приложения складывали туда `List<User>`, `List<Order>`, `Map<String, FeatureFlag>`. На чтении разработчики делали unchecked cast: `(List<User>) cache.get(key)`. После релиза один endpoint начал падать `ClassCastException`, но не в месте записи в cache, а спустя несколько слоёв в stream pipeline.

Разбери сам:

1. Где была потеря type-safety?

2. Почему компилятор не смог защитить код?

3. Почему ошибка проявилась не в момент записи?

4. Какой лог/метрика помогли бы быстрее найти ключ cache?

5. Какой API cache был бы безопаснее?

6. Нужен ли `Class<T>` parameter?

7. Достаточно ли `Class<T>` для `List<User>`?

8. Когда нужен `TypeReference<T>`?

9. Как написать regression test?

10. Что добавить в code review checklist?

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Generics — это не runtime-механизм полноценных типов**

   Middle часто думает, что `List<User>` живёт в runtime как отдельный тип. Senior сразу говорит про erasure и non-reifiable types.

2. **PECS — это API design, а не мнемоника ради собеса**

   Правильный wildcard делает API гибким без потери type-safety. Неправильный wildcard заставляет caller делать cast или копировать коллекции.

3. **Raw types — не просто warning**

   Raw type может занести ошибку в одну часть системы, а `ClassCastException` прилетит через несколько слоёв в другом месте.

4. **`Class<T>` не решает nested generics**

   `Class<User>` ок. `List<User>` через `Class<List>` уже теряет `User`. Для этого нужны `Type`, `ParameterizedType`, `TypeReference`.

5. **Bridge methods существуют из-за erasure**

   Это важно для понимания bytecode, stack traces, reflection, proxy/framework behaviour.

6. **Arrays и generics специально ведут себя по-разному**

   Arrays reified + covariant, generics erased + invariant. Это не случайная странность, а компромисс обратной совместимости.

---

## Типичные ошибки и антипаттерны

### 1. Raw type в новом коде

```java

import java.util.ArrayList;

import java.util.List;



class Example {

    List loadUsers() {

        List result = new ArrayList();

        result.add("not a user");

        return result;

    }

}

```

Почему плохо:

- компилятор не контролирует тип элементов;

- warnings часто игнорируются;

- ошибка проявляется позже;

- API не документирует контракт.

---

### 2. Unchecked cast после cache/framework boundary

```java

import java.util.List;

import java.util.Map;



class Example {

    @SuppressWarnings("unchecked")

    List<User> users(Map<String, Object> cache) {

        return (List<User>) cache.get("users");

    }

}



class User {}

```

Почему плохо:

- runtime не знает, что это именно `List<User>`;

- cast проверит только raw `List`;

- элемент неправильного типа упадёт позже при использовании.

---

### 3. `List<? extends Number>` и попытка добавлять элементы

```java

import java.util.List;



class Example {

    void addNumber(List<? extends Number> numbers) {

        // numbers.add(1); // нельзя

    }

}

```

Почему нельзя:

- фактический тип может быть `List<Double>`;

- добавление `Integer` нарушило бы type-safety.

---

### 4. `List<? super Integer>` и ожидание чтения как Integer

```java

import java.util.List;



class Example {

    void read(List<? super Integer> values) {

        Object value = values.get(0);

        // Integer i = values.get(0); // нельзя без cast

    }

}

```

Почему:

- фактический тип может быть `List<Object>`;

- читать безопасно только как `Object`.

---

### 5. Generic array creation

```java

import java.util.List;



class Example<T> {

    // T[] items = new T[10]; // нельзя

    // List<String>[] lists = new List<String>[10]; // нельзя

}

```

Почему:

- arrays требуют runtime component type;

- generic type parameter стирается;

- массив generic-типа создаёт дыру в type-safety.

---

### 6. Слишком generic API

```java

class Converter {

    public <T, R, C, E> R convert(T input, C context, E environment) {

        return null;

    }

}

```

Почему плохо:

- сигнатура выглядит умно, но не выражает domain;

- caller не понимает контракт;

- ошибки типов переносятся дальше;

- иногда обычные классы/интерфейсы читаются лучше.

---

## Практика руками

### Задача 1 — PECS copy

Реализуй метод:

```java

static <T> void copy(List<? extends T> src, List<? super T> dst)

```

Проверь на:

- `List<Integer>` → `List<Number>`;

- `List<Integer>` → `List<Object>`;

- `List<Double>` → `List<Number>`;

- `List<Number>` → `List<Integer>`.

Результат:

- какие кейсы компилируются;

- какие нет;

- почему.

---

### Задача 2 — raw type pollution

Сделай пример:

1. Создай `List<String>`.

2. Передай его в метод, принимающий raw `List`.

3. Добавь туда `Integer`.

4. Получи `ClassCastException` позже.

Результат:

- код;

- где компилятор предупреждал;

- где реально упало;

- почему это опасно в enterprise-коде.

---

### Задача 3 — type erasure через `javap`

Сделай generic class:

```java

class Box<T extends Number> {

    T value;



    T get() {

        return value;

    }

}

```

Скомпилируй:

```bash

javac Box.java

javap -c -p Box.class

```

Результат:

- до чего стёрся `T`;

- где виден erased type;

- что изменится без `extends Number`.

---

### Задача 4 — bridge method

Сделай `Node<T>` и `StringNode extends Node<String>`, переопредели `set`.

Скомпилируй:

```bash

javac Node.java StringNode.java

javap -c -p StringNode.class

```

Результат:

- найди bridge method;

- объясни, зачем он нужен;

- почему erasure ломала бы polymorphism без него.

---

### Задача 5 — TypeReference mini-lab

Сделай JSON-like API-заглушку:

```java

<T> T read(String json, Class<T> type)

```

Покажи ограничение для `List<User>`.

Потом спроектируй вариант:

```java

<T> T read(String json, TypeRef<T> type)

```

Результат:

- почему `Class<T>` недостаточно;

- что должен хранить `TypeRef`;

- где это встречается в Jackson/Spring.

---

### Задача 6 — wildcard API review

Возьми 5 методов и выбери правильную сигнатуру:

```java

void printAll(List<?> items)

void addIntegers(List<? super Integer> items)

double sum(List<? extends Number> numbers)

<T> T first(List<T> items)

<T> void copy(List<? extends T> src, List<? super T> dst)

```

Результат:

- для каждого метода объясни read/write contract;

- где wildcard нужен;

- где type parameter лучше wildcard.

---

## Interview questions

1. Что такое generics и какую проблему они решают?

2. Что такое type erasure?

3. До чего стирается `T`, если нет bound?

4. До чего стирается `T extends Number`?

5. Почему нельзя `new T()`?

6. Почему нельзя `new List<String>[10]`?

7. Почему `List<String>` не является `List<Object>`?

8. Чем `List<?>` отличается от raw `List`?

9. Что такое PECS?

10. Почему из `List<? extends Number>` можно читать `Number`, но нельзя добавлять `Integer`?

11. Почему в `List<? super Integer>` можно добавлять `Integer`, но читать можно только `Object`?

12. Что такое heap pollution?

13. Чем reifiable type отличается от non-reifiable type?

14. Почему arrays covariant, а generics invariant?

15. Что такое bridge method?

16. Зачем нужен `@SuppressWarnings("unchecked")` и почему им нельзя закрывать всё подряд?

17. Чем generic class отличается от generic method?

18. Когда лучше wildcard, а когда type parameter `<T>`?

19. Почему `Class<T>` недостаточно для `List<User>`?

20. Как frameworks обходят type erasure для nested generic types?

21. Как generics связаны с backward compatibility Java 5?

22. Почему `Optional<List<T>>` может быть нормальным, а `List<Optional<T>>` часто спорный дизайн?

23. Как бы ты спроектировал type-safe event bus?

24. Как бы ты спроектировал generic repository без потери type-safety?

25. Когда generics ухудшают API?

---

## Follow-up вопросы с подвохом

1. Можно ли проверить `obj instanceof List<String>`? Почему?

2. Почему `List<?>` безопаснее raw `List`?

3. Можно ли положить `null` в `List<? extends Number>`?

4. Почему `List<? super Integer>` не гарантирует, что первый элемент — `Integer`?

5. Что реально проверяет cast `(List<User>) value`?

6. Почему ошибка heap pollution часто падает позже, а не в месте загрязнения?

7. Если generic type стирается, почему reflection иногда показывает generic-параметры полей/методов?

8. Что делает компилятор, чтобы сохранить override после erasure?

9. Почему `T extends Comparable<T>` часто встречается в generic algorithms?

10. Что такое F-bounded polymorphism и где он встречается?

11. Почему `Enum<E extends Enum<E>>` выглядит так странно?

12. Когда `? extends T` в return type делает API неудобным?

13. Почему `List<Object>` хуже `List<?>` для метода, который только печатает элементы?

14. Можно ли сделать `static T value` в generic class? Почему?

15. Почему unchecked warning — это технический долг, а не “мусор компилятора”?

---

## Шпаргалка на 30 секунд

- Generics = compile-time type safety; runtime в основном через type erasure.

- `T` стирается до `Object`, `T extends Number` — до `Number`.

- `List<String>` не `List<Object>`: generics invariant.

- PECS: producer → `extends`, consumer → `super`.

- Raw types и unchecked casts = путь к heap pollution.

- `List<String>` — non-reifiable, `String[]` — reifiable.

- `Class<T>` не хранит `List<User>`; для nested generics нужен `TypeReference`/`ParameterizedType`.

- Bridge methods нужны, чтобы сохранить polymorphism после erasure.

---

## Что почитать дальше

1. [Oracle Java Tutorial — Generics](https://docs.oracle.com/javase/tutorial/java/generics/index.html)

   Базовый официальный tutorial: classes, methods, bounds, wildcards, erasure.

2. [Oracle Java Tutorial — Type Erasure](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html)

   Коротко и точно про стирание типов, bridge methods и последствия.

3. [JLS Chapter 4 — Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html)

   Официальная спецификация типов: parameterized types, raw types, reifiable types.

4. [JLS Chapter 5 — Conversions and Contexts](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html)

   Для unchecked conversions, capture conversion и того, почему компилятор ведёт себя “странно”.

5. [Angelika Langer — Java Generics FAQ](http://www.angelikalanger.com/GenericsFAQ/JavaGenericsFAQ.html)

   Большой deep dive по generics. Читать точечно: wildcards, erasure, reifiability, bridge methods.

6. `Effective Java`, Joshua Bloch — items про generics.

   Особенно полезно для API design, wildcards, warnings, varargs и type safety.

---

## Недостающие смежные темы

- Wildcards and PECS — отдельный граф, потому что на этом чаще всего валятся.

- Type Erasure — отдельный граф для bytecode, bridge methods, runtime limitations.

- Raw Types and Heap Pollution — production-ловушки и unchecked warnings.

- Generic Methods — inference, bounds, helper methods, capture.

- Reifiable and Non-Reifiable Types — почему `List<String>` нельзя проверить в runtime.

- TypeReference and Runtime Generic Types — Jackson/Spring/Reflection boundary.

- F-bounded Polymorphism — Senior+/library design тема.

- [[03_Java_Core/Collections Framework Deep Dive|Collections API Design]] — как generics влияют на публичные API.

---

## Критерии закрытия темы

- [ ] Могу объяснить generics без фразы “это просто типы в скобках”.

- [ ] Могу объяснить type erasure.

- [ ] Могу объяснить, почему `List<String>` не `List<Object>`.

- [ ] Могу применять PECS без заучивания.

- [ ] Могу объяснить `extends` vs `super` на чтении/записи.

- [ ] Могу объяснить raw type vs `List<?>`.

- [ ] Могу воспроизвести heap pollution.

- [ ] Могу через `javap` показать erasure.

- [ ] Могу найти bridge method.

- [ ] Могу объяснить `Class<T>` vs `TypeReference<T>`.

- [ ] Могу спроектировать type-safe generic API.

- [ ] Могу ответить на 20+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Понимаю type erasure | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Применяю PECS | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Понимаю raw/heap pollution | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Понимаю runtime generic limits | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Умею проектировать generic API | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[03_Java_Core/Java Core Master Map|Java Core Master Map]]

- [[03_Java_Core/Collections Framework Deep Dive|Collections]]

- Wildcards and PECS

- Type Erasure

- Raw Types and Heap Pollution

- [[03_Java_Core/Reflection|Reflection]]

- TypeReference and Runtime Generic Types

- [[03_Java_Core/Functional Interfaces Predicate Consumer Supplier Function|Functional Interfaces Predicate Consumer Supplier Function]]
