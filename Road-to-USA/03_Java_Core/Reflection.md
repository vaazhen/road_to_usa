---
type: skill
area: Java Core
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - java-core
related:
---

# Reflection — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: понимать reflection не как “достать private field”, а как runtime-механизм, на котором держатся Spring, Jackson, JPA, DI, serialization, proxies, annotations, testing tools и часть observability/instrumentation. Senior должен знать не только API, но и границы: performance, encapsulation, modules, type erasure, security и framework compatibility.

---

## TL;DR

Reflection позволяет во время выполнения читать metadata о классах, методах, полях, конструкторах, annotations, generic signatures и вызывать/создавать их динамически. Это мощный механизм для frameworks, но в application-коде он должен быть ограничен: reflection ломает compile-time safety, усложняет static analysis, может конфликтовать с JPMS/encapsulation, AOT/native image и давать ошибки далеко от причины.

---

## Mental model

Представь обычный Java-код как работу с человеком по паспорту: ты заранее знаешь его имя, роль, методы связи и договор.

Reflection — это работа через архив документов и универсальный манипулятор: ты можешь открыть карточку любого человека, прочитать поля, найти доступные действия и даже вызвать действие по имени. Это позволяет построить универсальные системы: DI container, JSON mapper, ORM, validator.

Где метафора ломается: архив показывает не ровно исходный Java-код, а runtime/JVM-модель. Компилятор мог добавить synthetic/bridge methods, generics частично стёрты, modules могут закрыть доступ, а private field — это не “можно трогать”, даже если технически иногда получается.

---

## Как это работает внутри

### 1. `Class<T>` — входная точка

`Class<T>` представляет runtime-класс/интерфейс/array/primitive/void.

Получить `Class` можно разными способами:

```java

Class<String> a = String.class;

Class<?> b = "hello".getClass();

Class<?> c = Class.forName("java.lang.String");

```

Senior-нюанс:

- `Class.forName(...)` может загрузить и инициализировать класс;

- class loading зависит от `ClassLoader`;

- в app servers/plugins/tests может быть несколько class loaders;

- `Class<?>` означает “класс неизвестного типа”, это безопаснее raw `Class`.

---

### 2. Public vs declared members

Разница критична:

```java

import java.lang.reflect.Field;

import java.lang.reflect.Method;



class Example {

    void inspect(Class<?> type) {

        Field[] publicFields = type.getFields();

        Field[] declaredFields = type.getDeclaredFields();



        Method[] publicMethods = type.getMethods();

        Method[] declaredMethods = type.getDeclaredMethods();

    }

}

```

Смысл:

- `getFields()` — public поля, включая inherited;

- `getDeclaredFields()` — поля, объявленные в конкретном классе, включая private, но без inherited;

- `getMethods()` — public методы, включая inherited;

- `getDeclaredMethods()` — методы, объявленные в конкретном классе.

Типичная ошибка: ожидать private field из superclass через `getDeclaredFields()` текущего класса.

---

### 3. `Field`, `Method`, `Constructor`

Core reflection работает через объекты:

- `Field` — поле;

- `Method` — метод;

- `Constructor<T>` — конструктор;

- `Parameter` — параметр;

- `RecordComponent` — компонент record;

- `AnnotatedElement` — что-то, что может иметь annotations.

Пример вызова метода:

```java

import java.lang.reflect.Method;



class Example {

    public String hello(String name) {

        return "Hello, " + name;

    }



    static Object callHello() throws Exception {

        Example target = new Example();

        Method method = Example.class.getDeclaredMethod("hello", String.class);

        return method.invoke(target, "Max");

    }

}

```

Senior-нюанс: exception, брошенный внутри invoked method, будет обёрнут в `InvocationTargetException`.

---

### 4. `setAccessible` / `trySetAccessible`

Reflection может пытаться подавить Java language access checks:

```java

field.setAccessible(true);

```

Но в современных Java это ограничено:

- module boundaries;

- strong encapsulation;

- `InaccessibleObjectException`;

- runtime flags `--add-opens`;

- framework/runtime policy.

Senior-нюанс: “у меня локально работает `setAccessible(true)`” не значит, что это стабильно в Java 17/21/25, в модульном приложении, native image или с security/hardening settings.

---

### 5. Annotations через reflection

Чтобы annotation была доступна в runtime, нужен retention:

```java

import java.lang.annotation.Retention;

import java.lang.annotation.RetentionPolicy;



@Retention(RetentionPolicy.RUNTIME)

@interface Audited {

}

```

Если retention `SOURCE` или `CLASS`, обычная runtime reflection её не увидит.

Senior-нюанс:

- annotations сами по себе ничего не делают;

- кто-то должен их читать: Spring, Hibernate, Bean Validation, Jackson, custom processor;

- runtime annotations — reflection path;

- compile-time processing — annotation processing path.

---

### 6. Reflection и generics

Из-за type erasure runtime-тип объекта обычно не хранит `List<User>` как полноценный runtime class.

Но generic signatures могут быть доступны у:

- fields;

- method return types;

- method parameters;

- superclass;

- interfaces.

Пример:

```java

import java.lang.reflect.Field;

import java.lang.reflect.ParameterizedType;

import java.util.List;



class User {}



class UserHolder {

    List<User> users;

}



class Example {

    static void inspect() throws Exception {

        Field field = UserHolder.class.getDeclaredField("users");



        System.out.println(field.getType());        // interface java.util.List

        System.out.println(field.getGenericType()); // java.util.List<User>



        if (field.getGenericType() instanceof ParameterizedType pt) {

            System.out.println(pt.getActualTypeArguments()[0]);

        }

    }

}

```

Senior-нюанс: generic metadata может быть доступна из signatures, но `new ArrayList<User>().getClass()` всё равно не даст `User`.

---

### 7. Reflection и records

Для records есть `RecordComponent`:

```java

record UserDto(long id, String email) {}



class Example {

    static void inspect() {

        for (var component : UserDto.class.getRecordComponents()) {

            System.out.println(component.getName() + " -> " + component.getType());

        }

    }

}

```

Senior-нюанс: modern frameworks должны уметь работать с records, canonical constructor, parameter names и annotations на components/accessors/constructor parameters.

---

### 8. Reflection и sealed classes

`Class` умеет показывать sealed metadata:

```java

sealed interface Command permits CreateUser {}



record CreateUser(String email) implements Command {}



class Example {

    static void inspect() {

        System.out.println(Command.class.isSealed());

        for (Class<?> subtype : Command.class.getPermittedSubclasses()) {

            System.out.println(subtype.getName());

        }

    }

}

```

Senior-нюанс: reflection показывает permitted subclasses, но это не заменяет нормальную архитектуру dispatch-а.

---

### 9. Dynamic proxies

JDK dynamic proxy создаёт runtime-объект, который реализует интерфейсы, а вызовы перенаправляет в `InvocationHandler`.

```java

import java.lang.reflect.InvocationHandler;

import java.lang.reflect.Proxy;



interface Service {

    String call(String value);

}



class Example {

    static Service proxy() {

        InvocationHandler handler = (proxy, method, args) -> {

            if (method.getName().equals("call")) {

                return "proxied " + args[0];

            }

            throw new UnsupportedOperationException(method.getName());

        };



        return (Service) Proxy.newProxyInstance(

            Service.class.getClassLoader(),

            new Class<?>[]{Service.class},

            handler

        );

    }

}

```

Senior-нюанс:

- JDK proxy работает через interfaces;

- для class-based proxy часто используют CGLIB/ByteBuddy;

- Spring AOP часто строится на proxy-модели;

- self-invocation в Spring AOP не проходит через proxy.

---

### 10. Reflection vs MethodHandle

`MethodHandle` из `java.lang.invoke` — более низкоуровневый, типизированный и JVM-friendly механизм динамического вызова.

Senior-уровень:

- reflection удобнее для metadata;

- `MethodHandle` может быть лучше для hot dynamic invocation;

- `LambdaMetafactory`/invokedynamic/framework internals могут использовать invoke infrastructure;

- обычному application-коду редко надо руками заменять reflection на MethodHandle без профилирования.

---

### 11. Performance

Reflection обычно медленнее прямого вызова из-за:

- lookup;

- access checks;

- boxing/varargs/object arrays;

- dynamic dispatch;

- потери compile-time оптимизаций;

- exception wrapping.

Но Senior не должен говорить “reflection всегда медленная”. Frameworks часто:

- сканируют metadata один раз на startup;

- кешируют `Field/Method/Constructor`;

- генерируют bytecode;

- используют MethodHandles;

- используют annotation indexes;

- делают AOT processing.

---

### 12. Reflection и AOT/native image

Reflection динамична, поэтому AOT/native-image runtime не всегда может сам понять, какие классы/поля/методы нужны.

Проблемы:

- metadata может быть выкинута;

- dynamic class loading ограничен;

- нужны reflection hints/config;

- Spring AOT/GraalVM configs становятся важными.

Senior-нюанс: код, который нормально работает на JVM, может упасть в native image, если reflection usage не объявлен.

---

### 13. Security / encapsulation / modules

Reflection может нарушать инкапсуляцию. Современная Java сильнее защищает внутренности модулей.

Проблемные зоны:

- доступ к `private`;

- доступ к JDK internals;

- `--add-opens`;

- illegal reflective access;

- `InaccessibleObjectException`;

- libraries, которые завязаны на internal APIs.

Senior-правило: если для работы библиотеки нужны пачки `--add-opens`, это technical risk, который надо фиксировать upgrade-ом библиотеки или сменой подхода.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Что такое reflection.

2. Что является входной точкой: `Class<T>`.

3. Какие metadata можно читать: fields, methods, constructors, annotations, generic signatures, record/sealed metadata.

4. Что можно делать динамически: создавать объекты, читать/писать поля, вызывать методы, создавать proxies.

5. Где используется: Spring DI/AOP, Jackson, JPA, validation, test frameworks, serialization, tools.

6. Где ломается: type erasure, access/module boundaries, performance, AOT/native image, security, private/internal API.

7. Когда не использовать: обычная бизнес-логика, hot path без кеша, замена нормального polymorphism/API.

8. Как использовать безопасно: кешировать metadata, ограничивать область, проверять exceptions, не глушить warnings, тестировать на нужной Java version/runtime.

---

## Production case

Сценарий для самостоятельного разбора:

> После миграции сервиса с Java 8 на Java 17/21 библиотека, которая через reflection читала private fields из JDK/internal classes, начала падать `InaccessibleObjectException`. Локально разработчик добавил `--add-opens`, сервис запустился, но в production Docker image/Helm chart этот flag забыли. После деплоя часть endpoints не поднялась, потому что Spring context failed during startup.

Разбери сам:

1. Почему это проявилось только после migration?

2. Что именно изменилось в доступе к internals?

3. Почему `setAccessible(true)` больше не является универсальным решением?

4. Где искать stack trace root cause?

5. Как понять, какая библиотека делает illegal reflective access?

6. Почему `--add-opens` — workaround, а не нормальный fix?

7. Какой долгосрочный fix?

8. Как проверить это в CI?

9. Как добавить compatibility test для Docker image?

10. Как описать risk в migration plan?

Ожидаемый Senior-вывод: reflection пересекает границы инкапсуляции, и upgrade Java version/framework/tooling может сломать код ещё на startup.

---

## Что упускают на Middle, но обязаны знать на Senior

1. **Reflection показывает JVM/runtime model, не чистую Java source model**

   Там есть synthetic/bridge methods, class loaders, modules, protection domains, record/sealed metadata.

2. **`getDeclaredX` не значит “всё, включая родителей”**

   `declared` — только объявленное в данном классе. Inherited private fields/methods нужно поднимать по superclass chain.

3. **Generic metadata частично доступна, но erasure никуда не исчезает**

   `Field.getGenericType()` может показать `List<User>`, но runtime object `new ArrayList<User>()` не хранит `User`.

4. **Reflection exceptions надо unwrap-ить правильно**

   `InvocationTargetException` скрывает реальное исключение из вызванного метода.

5. **JPMS и strong encapsulation меняют правила игры**

   `setAccessible(true)` может не сработать. Появляется `InaccessibleObjectException` и необходимость `--add-opens`.

6. **Frameworks не “магические”**

   Spring/Jackson/JPA читают constructors, methods, fields, annotations, parameter names, generic signatures и часто кешируют metadata.

7. **AOT/native image требует явных reflection hints**

   Dynamic reflection ломает closed-world analysis.

---

## Типичные ошибки и антипаттерны

### 1. Reflection в бизнес-логике вместо нормального API

```java

import java.lang.reflect.Method;



class Example {

    Object call(Object target, String methodName) throws Exception {

        Method method = target.getClass().getDeclaredMethod(methodName);

        method.setAccessible(true);

        return method.invoke(target);

    }

}

```

Почему плохо:

- нет compile-time safety;

- IDE/refactoring не защищают;

- ошибки всплывают в runtime;

- security/encapsulation risk;

- сложно тестировать и сопровождать.

---

### 2. Игнорирование `InvocationTargetException`

```java

import java.lang.reflect.Method;



class Example {

    Object invoke(Object target, Method method) throws Exception {

        try {

            return method.invoke(target);

        } catch (Exception e) {

            throw new RuntimeException("Reflection failed");

        }

    }

}

```

Почему плохо:

- потерян original cause;

- incident stack trace становится бесполезным;

- нужно доставать `InvocationTargetException.getCause()`.

---

### 3. `getDeclaredFields()` без superclass traversal

```java

class Parent {

    private String id;

}



class Child extends Parent {

    private String name;

}

```

Ошибка:

```java

Child.class.getDeclaredFields(); // только name, не id

```

Почему плохо:

- mapper/validator пропускает inherited fields;

- баги в DTO/entity hierarchy;

- особенно опасно в custom framework-like коде.

---

### 4. Runtime annotation без `RUNTIME` retention

```java

import java.lang.annotation.Retention;

import java.lang.annotation.RetentionPolicy;



@Retention(RetentionPolicy.CLASS)

@interface Audited {

}

```

Потом:

```java

boolean present = SomeClass.class.isAnnotationPresent(Audited.class);

```

Почему ломается:

- annotation есть в class file, но не доступна runtime reflection;

- нужен `RetentionPolicy.RUNTIME`, если читать через reflection.

---

### 5. Reflection + generics с ложной уверенностью

```java

import java.util.ArrayList;

import java.util.List;



class Example {

    void run() {

        List<String> names = new ArrayList<>();

        System.out.println(names.getClass()); // class java.util.ArrayList

    }

}

```

Почему недостаточно:

- runtime class не знает `String`;

- для generic info смотри declarations/signatures, не instance class.

---

### 6. Не кешировать reflection lookup в hot path

```java

class Example {

    Object read(Object target, String fieldName) throws Exception {

        var field = target.getClass().getDeclaredField(fieldName);

        field.setAccessible(true);

        return field.get(target);

    }

}

```

Почему плохо:

- lookup делается каждый вызов;

- access checks и metadata search повторяются;

- hot path может деградировать.

---

### 7. `--add-opens` как постоянная архитектура

```bash

--add-opens java.base/java.lang=ALL-UNNAMED

```

Почему опасно:

- workaround может сломаться при upgrade;

- скрывает устаревшую библиотеку;

- увеличивает поверхность доступа;

- усложняет runtime/deployment.

---

## Практика руками

### Задача 1 — inspect class metadata

Создай класс с:

- private field;

- public method;

- private method;

- constructor;

- annotation;

- superclass.

Напиши inspector, который выводит:

- public fields/methods;

- declared fields/methods;

- superclass chain;

- modifiers;

- annotations.

Результат:

- таблица отличий `getX` vs `getDeclaredX`;

- вывод, где потерялись inherited private members.

---

### Задача 2 — `InvocationTargetException`

Сделай метод, который бросает `IllegalStateException`.

Вызови его через reflection.

Результат:

- поймай `InvocationTargetException`;

- выведи wrapper stack trace;

- выведи real cause;

- объясни, что логировать в production.

---

### Задача 3 — annotation retention

Создай 3 annotations:

- `SOURCE`;

- `CLASS`;

- `RUNTIME`.

Повесь их на класс/метод.

Результат:

- какие видны через reflection;

- почему;

- где нужен annotation processor вместо runtime reflection.

---

### Задача 4 — generic field inspection

Создай:

```java

class Holder {

    List<User> users;

    Map<String, Order> orders;

}

```

Через reflection достань:

- `getType`;

- `getGenericType`;

- `ParameterizedType`;

- actual type arguments.

Результат:

- таблица raw type vs generic type;

- объяснение type erasure boundary.

---

### Задача 5 — record/sealed reflection

Создай:

- record DTO;

- sealed interface с permitted subclasses.

Через reflection проверь:

- `isRecord`;

- `getRecordComponents`;

- `isSealed`;

- `getPermittedSubclasses`.

Результат:

- вывод;

- где это полезно framework-ам.

---

### Задача 6 — mini DI container

Сделай аннотации:

```java

@Component

@Inject

```

Сделай простой container:

- найти классы вручную списком;

- создать instance через constructor;

- внедрить dependency;

- обработать missing dependency.

Результат:

- минимальный working code;

- где нужны reflection и annotations;

- какие ограничения у игрушечного DI.

---

### Задача 7 — JDK dynamic proxy

Создай interface `PaymentService`.

Сделай proxy, который:

- логирует method name;

- меряет время;

- вызывает target;

- корректно пробрасывает exception cause.

Результат:

- код;

- объяснение, почему JDK proxy требует interface;

- связь со Spring AOP.

---

### Задача 8 — performance cache

Сделай 2 версии:

1. каждый раз `getDeclaredField`;

2. кеш `Map<Class<?>, Map<String, Field>>`.

Результат:

- грубый замер;

- почему это не JMH;

- вывод, зачем frameworks кешируют metadata.

---

### Задача 9 — module/access failure lab

На Java 17+ попробуй получить доступ к private/internal JDK field/method.

Результат:

- какая exception;

- что делает `--add-opens`;

- почему это risk;

- как это связано с Java migration.

---

### Задача 10 — Reflection vs MethodHandle mini-lab

Для одного метода сделай вызов через:

- direct call;

- reflection `Method.invoke`;

- `MethodHandle`.

Результат:

- код;

- грубое сравнение;

- почему без JMH нельзя делать строгий benchmark;

- когда MethodHandle вообще стоит рассматривать.

---

## Interview questions

1. Что такое reflection?

2. Что представляет `Class<T>`?

3. Как получить объект `Class`?

4. Чем `getFields` отличается от `getDeclaredFields`?

5. Чем `getMethods` отличается от `getDeclaredMethods`?

6. Как достать private field?

7. Почему `setAccessible(true)` может не сработать?

8. Что такое `InaccessibleObjectException`?

9. Как JPMS влияет на reflection?

10. Что такое `InvocationTargetException`?

11. Почему важно доставать `getCause()`?

12. Как reflection связан с annotations?

13. Почему annotation может быть не видна runtime?

14. Что такое `RetentionPolicy.RUNTIME`?

15. Как reflection связан с Spring DI?

16. Как reflection связан с Jackson?

17. Как reflection связан с JPA/Hibernate?

18. Почему reflection усложняет static analysis?

19. Как reflection связан с type erasure?

20. Чем `getType` отличается от `getGenericType`?

21. Что такое `ParameterizedType`?

22. Почему `new ArrayList<User>().getClass()` не даёт `User`?

23. Как frameworks обходят type erasure?

24. Что такое dynamic proxy?

25. Почему JDK proxy требует interface?

26. Чем JDK proxy отличается от class-based proxy?

27. Как reflection связан со Spring AOP self-invocation problem?

28. Почему reflection может быть медленнее прямого вызова?

29. Как уменьшить reflection overhead?

30. Когда MethodHandle лучше reflection?

31. Почему reflection опасна в hot path?

32. Почему reflection опасна для AOT/native image?

33. Что такое reflection hints/config?

34. Почему `--add-opens` — technical debt?

35. Что такое synthetic member?

36. Что такое bridge method?

37. Как reflection показывает record components?

38. Как reflection показывает sealed permitted subclasses?

39. Когда reflection оправдана в application-коде?

40. Когда reflection — явный smell?

---

## Follow-up вопросы с подвохом

1. Если reflection может вызвать private method, значит ли это, что private больше не защищает?

2. Почему `getDeclaredFields()` не возвращает private fields родителя?

3. Почему `Class.forName` может иметь side effects?

4. Почему `method.invoke` возвращает `Object`?

5. Почему exception внутри invoked method оборачивается?

6. Можно ли через reflection вызвать constructor без public modifier?

7. Почему это может сломаться в Java 17+ modules?

8. Чем runtime annotation processing отличается от compile-time annotation processing?

9. Почему `@Retention(CLASS)` иногда полезна, хотя reflection её не видит?

10. Почему Spring может работать быстрее, чем “ручная reflection на каждый запрос”?

11. Почему reflection-heavy код сложнее для GraalVM Native Image?

12. Почему IDE refactoring не защищает строковые имена методов?

13. Если generic info стёрта, почему `Field.getGenericType()` иногда показывает `List<User>`?

14. Почему dynamic proxy не может проксировать обычный class?

15. Почему CGLIB/ByteBuddy имеют проблемы с final classes/methods?

16. Почему records/sealed требуют обновлённого framework/tooling?

17. Почему reflection может открыть security boundary?

18. Почему `setAccessible(true)` лучше не использовать в domain code?

19. Как reflection может сломать инкапсуляцию immutable объекта?

20. Как бы ты нашёл библиотеку, которая делает illegal reflective access?

---

## Шпаргалка на 30 секунд

- Reflection = runtime metadata + dynamic access к class/field/method/constructor/annotations.

- `Class<T>` — входная точка; `Class<?>` безопаснее raw `Class`.

- `getX` = public + inherited; `getDeclaredX` = объявленное в этом классе.

- `InvocationTargetException` оборачивает exception из вызванного метода.

- Runtime annotations видны только с `RetentionPolicy.RUNTIME`.

- Type erasure остаётся: instance class не знает `List<User>`, но declaration signature может хранить generic metadata.

- JPMS/strong encapsulation ограничивают `setAccessible`.

- Dynamic proxy работает через interfaces; class proxy требует других механизмов.

- Reflection в hot path — только с кешем/профилированием.

- AOT/native image требует reflection hints/config.

---

## Что почитать дальше

1. [Oracle Java 25 — `java.lang.reflect`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/package-summary.html)

   Главная карта core reflection: fields, methods, constructors, proxy, parameterized types, record components, JVM/runtime model.

2. [Oracle Java 25 — `Class<T>`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Class.html)

   Входная точка reflection: class metadata, records, sealed, annotations, modules, hidden classes.

3. [Oracle Java 25 — `AccessibleObject`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/AccessibleObject.html)

   Для понимания access checks, `setAccessible`, `trySetAccessible`, `canAccess`.

4. [Oracle Java 25 — `java.lang.annotation`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/annotation/package-summary.html)

   Retention, Target, annotation model.

5. [Oracle Java 25 — `MethodHandle`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/invoke/MethodHandle.html)

   Для сравнения reflection-style dynamic invocation и invoke infrastructure.

6. [Spring Framework Reference — Core Technologies / IoC Container](https://docs.spring.io/spring-framework/reference/core.html)

   Читать после базовой reflection: как DI, bean metadata и proxies используются в реальном framework.

7. [Jackson Databind Documentation](https://github.com/FasterXML/jackson-databind)

   Для связи reflection, constructors, records, annotations и JSON binding.

---

## Недостающие смежные темы

- Annotations — retention/target/repeatable/inherited/annotation processing.

- Type Erasure — почему runtime generic types ограничены.

- Dynamic Proxy and Spring AOP — JDK proxy, CGLIB, ByteBuddy, self-invocation.

- [[05_JVM_Performance_Debug/ClassLoader|ClassLoader Basics]] — `Class.forName`, duplicate classes, plugin/appserver problems.

- Modules JPMS — exports/opens/readability, `InaccessibleObjectException`.

- Jackson Reflection Boundary — DTO/records/constructors/annotations.

- JPA Reflection and Proxies — entity lifecycle, lazy proxies, no-args constructors.

- MethodHandle and InvokeDynamic — advanced dynamic invocation.

- AOT Native Image Reflection Hints — reflection config, Spring AOT, GraalVM.

- [[03_Java_Core/Records Sealed Pattern Matching|Records Sealed Pattern Matching]] — reflection over record/sealed metadata.

---

## Критерии закрытия темы

- [ ] Могу объяснить reflection за 60 секунд.

- [ ] Могу объяснить `Class<T>` и `Class<?>`.

- [ ] Могу отличить `getX` и `getDeclaredX`.

- [ ] Могу вызвать method через reflection и правильно обработать `InvocationTargetException`.

- [ ] Могу объяснить annotation retention.

- [ ] Могу достать generic type у field/method через `ParameterizedType`.

- [ ] Могу объяснить, почему runtime object не хранит `List<User>`.

- [ ] Могу сделать простой JDK dynamic proxy.

- [ ] Могу объяснить связь reflection со Spring/Jackson/JPA.

- [ ] Могу объяснить JPMS/`InaccessibleObjectException`.

- [ ] Могу объяснить, почему reflection опасна для AOT/native image.

- [ ] Могу объяснить, когда использовать MethodHandle.

- [ ] Могу ответить на 30+ вопросов выше без подглядывания.

- [ ] Могу выполнить hands-on задачи 2, 4, 6, 7 и 9.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Core reflection API | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Annotations runtime model | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Generics + reflection | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Proxies | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Modules/access boundaries | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Framework boundaries | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[03_Java_Core/Java Core Master Map|Java Core Master Map]]

- [[03_Java_Core/Generics Deep Dive|Generics Deep Dive]]

- Type Erasure

- Annotations

- Dynamic Proxy and Spring AOP

- [[05_JVM_Performance_Debug/ClassLoader|ClassLoader Basics]]

- Modules JPMS

- Jackson Reflection Boundary

- JPA Reflection and Proxies

- MethodHandle and InvokeDynamic

- AOT Native Image Reflection Hints

- [[03_Java_Core/Records Sealed Pattern Matching|Records Sealed Pattern Matching]]
