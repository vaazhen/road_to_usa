---
type: skill
area: Java Core
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - java-core
related:
---

---

# Records / Sealed / Pattern Matching — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: не “знать новый синтаксис Java”, а уметь моделировать domain/data hierarchies через `record`, `sealed interface/class` и pattern matching так, чтобы код был безопаснее, проще для сопровождения и не превращался в procedural switch-помойку.

---

## TL;DR

`record` — это прозрачный носитель данных с автоматически сгенерированными accessor-ами, `equals/hashCode/toString` и canonical constructor. `sealed` ограничивает, кто может наследоваться/реализовывать тип, а pattern matching позволяет безопасно разбирать значения по типам и структуре, особенно в связке `sealed hierarchy + records + switch`.

Главная Senior-мысль: эти фичи нужны не ради “меньше boilerplate”, а ради точного моделирования конечных наборов состояний/событий/команд и compile-time проверки полноты обработки.

---

## Mental model

Представь backend-домен как паспортный контроль в аэропорту.

`record` — это паспорт: в нём явно перечислены данные, по которым объект определяется. Паспорт не должен внезапно менять имя владельца внутри себя и не должен скрывать дополнительные поля, которых нет на странице.

`sealed interface` — это список разрешённых типов документов: `Passport`, `Visa`, `ResidencePermit`. Пограничник заранее знает, какие документы вообще существуют в системе, и не обязан готовиться к “любому неизвестному наследнику из другого модуля”.

`pattern matching switch` — это стойка проверки, где для каждого разрешённого типа есть отдельная процедура. Если появился новый тип документа, компилятор заставит обновить обработку, если switch был exhaustive.

Где метафора ломается: Java не запрещает тебе написать плохую доменную модель. Можно сделать record с mutable `List`, sealed hierarchy с неправильными границами, огромный switch на 300 строк и назвать это “modern Java”. Senior должен видеть границу между data modeling и procedural mess.

---

## Как это работает внутри

### 1. Records — прозрачные носители данных

Минимальный record:

```java

public record UserDto(long id, String email) {

}

```

Компилятор генерирует:

- private final поля для компонентов;

- accessor-методы `id()` и `email()`;

- canonical constructor;

- `equals`;

- `hashCode`;

- `toString`.

Record явно говорит: “мой API совпадает с моим состоянием”.

Senior-нюанс: record — это не просто “короткий DTO”. Это **семантическое обещание**, что объект является прозрачным data carrier.

---

### 2. Record не равен полной immutability

Поля record-компонентов final, но объект внутри компонента может быть mutable:

```java

import java.util.List;



public record OrderView(long id, List<String> items) {

}

```

Проблема: ссылка на `items` final, но содержимое списка можно менять.

Senior обязан помнить:

- делать defensive copy в constructor;

- возвращать immutable/copy view;

- не хранить mutable collections без контроля;

- не путать shallow immutability и deep immutability.

---

### 3. Compact constructor

Compact constructor нужен для validation/normalization:

```java

public record Email(String value) {

    public Email {

        if (value == null || !value.contains("@")) {

            throw new IllegalArgumentException("Invalid email");

        }

        value = value.trim().toLowerCase();

    }

}

```

В compact constructor нельзя присваивать поля напрямую. Ты работаешь с параметрами, а присваивание в поля происходит автоматически после тела конструктора.

Senior-нюанс: compact constructor должен сохранять record invariant: если создать новый record из его accessor-ов, объект должен быть равен исходному по смыслу.

---

### 4. Когда record хорош

Record хорошо подходит для:

- immutable DTO;

- request/response payload;

- query projection;

- value object;

- event payload;

- command object;

- small local intermediate structure;

- composite key, если все компоненты корректно immutable.

---

### 5. Когда record плох

Record плох, если:

- объект имеет сложную identity/lifecycle;

- объект должен быть mutable;

- нужен lazy state/cache внутри объекта;

- нужно наследование от класса;

- нужно скрыть internal representation;

- equals/hashCode не должны строиться по всем компонентам;

- объект является JPA entity с lifecycle/proxy/mutable state;

- компонент содержит mutable collection без defensive copy.

---

### 6. Sealed classes/interfaces

Sealed type ограничивает набор прямых наследников:

```java

public sealed interface PaymentCommand

        permits CardPayment, CashPayment, CryptoPayment {

}



public record CardPayment(String cardToken, long amount) implements PaymentCommand {

}



public record CashPayment(long amount) implements PaymentCommand {

}



public record CryptoPayment(String wallet, long amount) implements PaymentCommand {

}

```

Смысл: автор типа контролирует, какие варианты доменной модели существуют.

Каждый наследник sealed type должен быть:

- `final`;

- `sealed`;

- `non-sealed`.

---

### 7. Sealed hierarchy как закрытая модель вариантов

Sealed хорошо подходит для:

- commands;

- domain events;

- state machine states;

- payment methods;

- validation results;

- parser AST;

- API operation result;

- error hierarchy, если набор ошибок контролируемый.

Пример:

```java

public sealed interface ValidationResult

        permits Valid, Invalid {

}



public record Valid() implements ValidationResult {

}



public record Invalid(String reason) implements ValidationResult {

}

```

Senior-нюанс: sealed — это про **закрытую и контролируемую модель вариантов**. Если домен должен расширяться плагинами/внешними модулями, sealed может мешать.

---

### 8. Pattern matching for `instanceof`

До pattern matching:

```java

if (obj instanceof String) {

    String s = (String) obj;

    System.out.println(s.length());

}

```

С pattern matching:

```java

if (obj instanceof String s) {

    System.out.println(s.length());

}

```

Это убирает ручной cast и снижает риск ошибки.

Senior-нюанс: это не повод писать `if/else` по типам везде. Иногда polymorphism лучше.

---

### 9. Pattern matching for `switch`

На Java 21 можно делать switch по типовым pattern-ам:

```java

static String describe(Object value) {

    return switch (value) {

        case String s -> "string: " + s;

        case Integer i -> "int: " + i;

        case null -> "null";

        default -> "other";

    };

}

```

С sealed hierarchy switch может быть exhaustive без `default`:

```java

static String describe(PaymentCommand command) {

    return switch (command) {

        case CardPayment c -> "card";

        case CashPayment c -> "cash";

        case CryptoPayment c -> "crypto";

    };

}

```

Senior-нюанс: отсутствие `default` иногда полезно. Если добавится новый subtype, компилятор заставит обновить switch.

---

### 10. Record patterns

Record patterns позволяют destructuring record-компонентов:

```java

record Point(int x, int y) {}



static int sum(Object value) {

    return switch (value) {

        case Point(int x, int y) -> x + y;

        default -> 0;

    };

}

```

Nested record patterns:

```java

record Address(String city) {}

record User(String name, Address address) {}



static String city(Object value) {

    return switch (value) {

        case User(String name, Address(String city)) -> city;

        default -> "unknown";

    };

}

```

Senior-нюанс: destructuring удобен для data navigation, но глубокий nested pattern может ухудшить читаемость и error-handling.

---

### 11. Exhaustiveness

Exhaustive switch покрывает все возможные варианты.

Для sealed hierarchy это особенно мощно:

```java

sealed interface Result permits Success, Failure {}



record Success(String value) implements Result {}

record Failure(String message) implements Result {}



static String unwrap(Result result) {

    return switch (result) {

        case Success s -> s.value();

        case Failure f -> f.message();

    };

}

```

Если добавить новый subtype:

```java

record Timeout(long millis) implements Result {}

```

то switch должен быть обновлён.

Senior-нюанс: `default` может скрыть проблему. Для закрытых domain hierarchies лучше дать компилятору проверять полноту.

---

### 12. Guards / `when`

Pattern switch поддерживает guard-условия:

```java

static String classify(Object value) {

    return switch (value) {

        case String s when s.isBlank() -> "blank";

        case String s -> "string";

        case Integer i when i > 0 -> "positive";

        case Integer i -> "integer";

        default -> "other";

    };

}

```

Senior-нюанс: порядок case важен. Более общий pattern выше более конкретного может сделать case недостижимым.

---

### 13. `null` в switch

Исторически `switch` был null-hostile. Pattern matching for switch позволяет явно обработать `case null`.

```java

static String describe(Object value) {

    return switch (value) {

        case null -> "null";

        case String s -> s;

        default -> "other";

    };

}

```

Senior-нюанс: если `null` возможен в домене, обработай его явно. Если невозможен — лучше валидировать boundary и не тащить null в core domain.

---

### 14. Records + Jackson / Spring / JPA

Records нормально подходят для DTO/request/response при современном Jackson/Spring, но для JPA entity обычно плохи:

- JPA entity имеет identity/lifecycle;

- часто нужен no-args constructor;

- часто используется proxy/lazy loading;

- поля entity mutable;

- equals/hashCode у entity — отдельная сложная тема;

- record final и state-driven equality.

Senior-правило: record для boundary data и value objects — хорошо; record как JPA entity — почти всегда red flag.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Дай определение `record`.

2. Объясни, почему record — это semantic data carrier, а не просто Lombok replacement.

3. Объясни, что sealed ограничивает набор наследников.

4. Свяжи sealed с exhaustive pattern matching.

5. Объясни, что pattern matching убирает ручные cast-ы и делает обработку вариантов безопаснее.

6. Назови production-case: commands/events/results/state machine.

7. Назови риски: mutable components in records, JPA entities, huge switch, default hiding missing cases, framework compatibility.

8. Скажи, когда НЕ использовать: open extension model, complex lifecycle entity, polymorphism/strategy лучше switch.

---

## Production case

Сценарий для самостоятельного разбора:

> В сервисе платежей была иерархия `PaymentMethod`: `Card`, `Cash`, `Crypto`. Обработчик был написан через `if/else instanceof`. Потом добавили `BankTransfer`, но один из обработчиков забыли обновить. В production платежи нового типа попадали в default-ветку и получали общий отказ “unsupported payment”. Ошибка проявилась только после запуска партнёра, который присылал новый тип.

Разбери сам:

1. Почему ошибка не была поймана компилятором?

2. Как sealed hierarchy помогла бы ограничить модель?

3. Как exhaustive switch помог бы поймать missing case?

4. Почему `default` мог скрыть проблему?

5. Как переписать модель через `sealed interface + records`?

6. Где лучше оставить polymorphism вместо switch?

7. Как покрыть regression test?

8. Какой monitoring/alert помог бы заметить рост unsupported payment?

9. Как документировать добавление нового subtype?

10. Что добавить в code review checklist?

Ожидаемый Senior-вывод: проблема не в `instanceof` как таковом, а в том, что модель вариантов была не выражена в типовой системе.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Record — не просто “короткий класс”**

   Это прозрачный data carrier, где состояние определяет API. Если нужно скрыть representation или управлять identity/lifecycle — record может быть неправильным выбором.

2. **Record не гарантирует deep immutability**

   `record User(List<Role> roles)` всё ещё может быть mutable через содержимое списка.

3. **Sealed — это modeling tool**

   Не “модный final”, а способ сказать: “в этой domain hierarchy существует конечный набор вариантов”.

4. **Exhaustive switch — compile-time safety**

   Для sealed hierarchy отсутствие `default` может быть преимуществом, потому что компилятор заставит обработать новый subtype.

5. **Pattern matching не заменяет polymorphism**

   Если каждый subtype сам должен знать поведение — polymorphism/strategy может быть лучше. Если обработка является external operation над закрытым набором вариантов — pattern switch часто уместен.

6. **Framework boundary важен**

   Records, sealed classes и pattern matching могут требовать свежего Jackson/Spring/Hibernate/tooling. Нельзя думать только языком, нужно думать ecosystem compatibility.

---

## Типичные ошибки и антипаттерны

### 1. Record с mutable collection без defensive copy

```java

import java.util.List;



public record UserRoles(long userId, List<String> roles) {

}

```

Почему плохо:

- `roles` можно изменить снаружи после создания record;

- `equals/hashCode` могут измениться;

- объект выглядит immutable, но не является им по содержимому.

---

### 2. Record как JPA entity

```java

public record UserEntity(Long id, String email) {

}

```

Почему плохо:

- entity имеет lifecycle и identity;

- JPA часто работает с proxy/lazy loading;

- entity обычно mutable;

- record final;

- equals/hashCode автоматически строятся по компонентам, что часто не подходит entity.

---

### 3. Огромный switch как god-method

```java

sealed interface Command permits CreateUser, DeleteUser, BlockUser {}



record CreateUser(String email) implements Command {}

record DeleteUser(long id) implements Command {}

record BlockUser(long id, String reason) implements Command {}



class CommandHandler {

    void handle(Command command) {

        switch (command) {

            case CreateUser c -> {

                // 100 строк логики

            }

            case DeleteUser d -> {

                // 100 строк логики

            }

            case BlockUser b -> {

                // 100 строк логики

            }

        }

    }

}

```

Почему плохо:

- switch стал центром всей бизнес-логики;

- сложнее тестировать;

- нарушается separation of concerns;

- handler registry/strategy может быть лучше.

---

### 4. `default` в switch по sealed hierarchy

```java

static String describe(PaymentCommand command) {

    return switch (command) {

        case CardPayment c -> "card";

        default -> "other";

    };

}

```

Почему опасно:

- новый subtype может тихо уйти в default;

- компилятор не заставит обработать все варианты;

- business bug уйдёт в production.

---

### 5. Pattern matching поверх плохой модели

```java

static String process(Object value) {

    return switch (value) {

        case String s -> "string";

        case Integer i -> "int";

        case java.util.Map<?, ?> m -> "map";

        case java.util.List<?> l -> "list";

        default -> "other";

    };

}

```

Почему плохо:

- `Object` на входе скрывает слабый контракт API;

- pattern matching маскирует отсутствие нормальной domain model;

- лучше ввести явные типы/DTO/command hierarchy.

---

### 6. Record с business side effects

```java

public record Invoice(long id, long amount) {

    public void sendEmail() {

        // side effect

    }

}

```

Почему спорно:

- record должен быть transparent carrier;

- side effect внутри data carrier смешивает модель данных и поведение сервиса;

- лучше вынести в service/domain behavior по контексту.

---

## Практика руками

### Задача 1 — record vs class

Возьми обычный DTO-класс:

- private final fields;

- constructor;

- getters;

- equals;

- hashCode;

- toString.

Перепиши в record.

Результат:

- сколько кода исчезло;

- что стало явнее;

- какие ограничения появились;

- где record был бы плох.

---

### Задача 2 — defensive copy в record

Создай record:

```java

record UserRoles(long userId, List<String> roles) {}

```

Проверь:

1. Передай mutable `ArrayList`.

2. Измени список после создания record.

3. Проверь `roles`.

4. Исправь через defensive copy.

5. Проверь повторно.

Результат:

- тест, который ломает первую версию;

- исправленная версия;

- объяснение shallow vs deep immutability.

---

### Задача 3 — sealed payment model

Сделай модель:

```java

sealed interface PaymentMethod permits Card, Cash, Crypto {}

record Card(String token) implements PaymentMethod {}

record Cash() implements PaymentMethod {}

record Crypto(String wallet) implements PaymentMethod {}

```

Добавь switch-expression, который возвращает processing route.

Результат:

- switch без default;

- добавь новый subtype и посмотри compile error;

- объясни, почему это хорошо.

---

### Задача 4 — refactor `if/else instanceof`

Возьми код с цепочкой:

```java

if (event instanceof A) ...

else if (event instanceof B) ...

else ...

```

Перепиши через:

- sealed interface;

- records;

- pattern matching switch.

Результат:

- было/стало;

- где стало безопаснее;

- где могло стать хуже.

---

### Задача 5 — pattern matching vs polymorphism

Реализуй один и тот же кейс двумя способами:

1. sealed hierarchy + switch;

2. polymorphic method на subtype.

Кейс: расчёт комиссии для разных payment method.

Результат:

- таблица trade-offs;

- где легче добавить новый subtype;

- где легче добавить новую operation;

- какой вариант выберешь в enterprise service и почему.

---

### Задача 6 — record patterns

Создай:

```java

record Address(String city, String street) {}

record User(String name, Address address) {}

```

Сделай switch/instanceof pattern, который достаёт город через nested record pattern.

Результат:

- простой пример;

- пример, где nested pattern уже хуже читается;

- правило, где остановиться.

---

### Задача 7 — Jackson/Spring boundary

Сделай Spring/Jackson DTO record:

```java

record CreateUserRequest(String email, String password) {}

```

Проверь:

- десериализацию;

- validation annotations;

- null/missing fields;

- default values, если нужны.

Результат:

- что работает;

- что требует настройки;

- почему record нормален как request DTO, но не как JPA entity.

---

### Задача 8 — exhaustive error model

Сделай sealed model:

```java

sealed interface OperationResult permits Success, ValidationError, NotFound, Conflict {}

```

Обработай через switch.

Результат:

- API response mapping;

- добавь новый error type;

- докажи, что компилятор заставляет обновить mapper.

---

## Interview questions

1. Что такое record?

2. Что Java генерирует для record автоматически?

3. Чем record отличается от Lombok `@Value`?

4. Почему record — это semantic feature, а не просто boilerplate reduction?

5. Можно ли record наследовать от класса?

6. Можно ли record реализовать interface?

7. Почему record implicitly final?

8. Что такое canonical constructor?

9. Что такое compact constructor?

10. Что нельзя делать в compact constructor?

11. Почему record не гарантирует deep immutability?

12. Как сделать record с `List` внутри безопаснее?

13. Почему record обычно плох как JPA entity?

14. Когда record хорош как DTO?

15. Когда record хорош как value object?

16. Что такое sealed class/interface?

17. Чем `sealed` отличается от `final`?

18. Что значат `final`, `sealed`, `non-sealed` у наследников?

19. Когда sealed hierarchy полезна в domain modeling?

20. Когда sealed мешает архитектуре?

21. Что такое pattern matching for `instanceof`?

22. Что такое pattern matching for `switch`?

23. Что такое exhaustive switch?

24. Почему `default` в switch по sealed hierarchy может быть плох?

25. Что такое record pattern?

26. Что такое nested record pattern?

27. Как pattern matching связан с sealed classes?

28. Когда pattern switch лучше polymorphism?

29. Когда polymorphism лучше pattern switch?

30. Как pattern matching влияет на readability?

31. Что такое guard в pattern switch?

32. Почему порядок case важен?

33. Как pattern switch обрабатывает `null`?

34. Как sealed + records подходят для events/commands/results?

35. Какие проблемы могут быть с Jackson/Spring/Hibernate?

36. Как добавить новый subtype в sealed hierarchy безопасно?

37. Как протестировать exhaustive handling?

38. Почему `Object` + switch patterns может быть плохим API?

39. Как records влияют на equals/hashCode?

40. Почему record accessor не `getX()`, а `x()`?

---

## Follow-up вопросы с подвохом

1. Record immutable или нет?

2. Если record содержит `List`, может ли измениться `hashCode` после создания?

3. Можно ли переопределить accessor record-а так, чтобы он возвращал другое значение?

4. Почему это может нарушить semantic invariant record-а?

5. Почему record не должен скрывать representation?

6. Если record автоматически генерирует equals, всегда ли это хорошо?

7. Почему JPA entity и record конфликтуют концептуально?

8. Можно ли sealed interface сделать открытым для plugin architecture?

9. Что произойдёт, если наследник sealed type объявлен `non-sealed`?

10. Почему `default` может ухудшить exhaustive safety?

11. Если switch exhaustive сегодня, что будет после добавления нового permitted subtype?

12. Почему pattern matching не должен заменять нормальные domain interfaces?

13. Когда switch по типам — smell?

14. Когда switch по типам — нормальная архитектура?

15. Почему record patterns могут ухудшить читаемость?

16. Можно ли использовать sealed hierarchy для error handling вместо exceptions?

17. Где граница между command/event model и anemic DTO?

18. Почему sealed classes полезны для API response models?

19. Как versioning API влияет на sealed hierarchy?

20. Что будет, если external client прислал неизвестный subtype в JSON?

---

## Шпаргалка на 30 секунд

- `record` = transparent immutable-by-default data carrier, API совпадает с state.

- Record генерирует accessors, canonical constructor, `equals/hashCode/toString`.

- Record не даёт deep immutability: mutable components требуют defensive copy.

- `sealed` ограничивает permitted subtypes и помогает моделировать закрытый набор вариантов.

- `pattern matching switch` + sealed hierarchy = compile-time exhaustive handling.

- `default` в exhaustive switch может скрыть missing case.

- Pattern matching не заменяет polymorphism; выбирай по тому, что чаще меняется: variants или operations.

- Records хороши для DTO/value/event/command, но обычно плохи для JPA entity.

---

## Что почитать дальше

1. [JEP 395 — Records](https://openjdk.org/jeps/395)

   Читать goals/non-goals: record не объявляет “войну boilerplate”, а моделирует data as data.

2. [JEP 409 — Sealed Classes](https://openjdk.org/jeps/409)

   Читать goals и motivation: sealed ограничивает, кто может расширять hierarchy, и готовит почву для exhaustive pattern matching.

3. [JEP 441 — Pattern Matching for switch](https://openjdk.org/jeps/441)

   Читать goals: patterns in case labels, relaxed null handling, exhaustive safety.

4. [JEP 440 — Record Patterns](https://openjdk.org/jeps/440)

   Читать summary/goals: destructuring record values и nested patterns для data navigation.

5. [Oracle Java 21 Language Updates](https://docs.oracle.com/en/java/javase/21/language/)

   Практическая документация по language features Java 21.

6. `Effective Java`, Joshua Bloch — items про immutability, equals/hashCode, class design.

   Нужна как баланс: не каждая новая language feature делает модель лучше автоматически.

---

## Недостающие смежные темы

- [[03_Java_Core/Immutability Defensive Copy String|Immutability]] — records без понимания defensive copy дают ложную безопасность.

- [[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]] — records автоматически генерируют эти методы, но контракт всё равно надо понимать.

- JPA Entity equals hashCode — чтобы не пытаться заменить entity на record.

- Pattern Matching and Exhaustiveness — отдельный граф для dominance, guards, null, default.

- Sealed Hierarchies in Domain Modeling — где sealed помогает, а где мешает.

- DTO vs Entity vs Value Object — records чаще всего живут на boundary и в value objects.

- Jackson with Records and Sealed Types — framework-boundary, polymorphic JSON, validation.

- Strategy Pattern vs Pattern Switch — когда поведение лучше оставить в subtype.

- [[03_Java_Core/Java 21 to Java 25|Java 21 to Java 25]] — broader modern Java context.

---

## Критерии закрытия темы

- [ ] Могу объяснить record за 60 секунд.

- [ ] Могу назвать, что record генерирует автоматически.

- [ ] Могу объяснить semantic purpose record-а.

- [ ] Могу объяснить shallow vs deep immutability.

- [ ] Могу сделать defensive copy в record.

- [ ] Могу объяснить, почему record плох для JPA entity.

- [ ] Могу объяснить sealed class/interface.

- [ ] Могу объяснить `final/sealed/non-sealed` наследников.

- [ ] Могу спроектировать sealed hierarchy для commands/events/results.

- [ ] Могу объяснить exhaustive switch.

- [ ] Могу объяснить, почему `default` может быть вреден.

- [ ] Могу сравнить pattern switch и polymorphism.

- [ ] Могу использовать record patterns без unreadable nesting.

- [ ] Могу ответить на 30+ вопросов выше без подглядывания.

- [ ] Могу сделать hands-on задачи 2, 3, 5 и 8.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Records | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Record immutability pitfalls | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Sealed hierarchy modeling | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Pattern matching switch | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Pattern switch vs polymorphism | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Framework boundaries | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[03_Java_Core/Java Core Master Map|Java Core Master Map]]

- [[03_Java_Core/Java 21 to Java 25|Java 21 to Java 25]]

- [[03_Java_Core/Immutability Defensive Copy String|Immutability]]

- [[03_Java_Core/Object equals hashCode toString|Object equals hashCode toString]]

- DTO vs Entity vs Value Object

- JPA Entity equals hashCode

- Pattern Matching and Exhaustiveness

- Sealed Hierarchies in Domain Modeling

- Jackson with Records and Sealed Types

- Strategy Pattern vs Pattern Switch
