---
type: skill
area: Spring
level: senior
status: repeat
current_score: 3
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - spring
related:
---

---

# Spring Bean Lifecycle

## TL;DR

Spring Bean Lifecycle — это путь bean от описания в контейнере до уничтожения: регистрация `BeanDefinition`, создание объекта, внедрение зависимостей, lifecycle callbacks, обработка `BeanPostProcessor`, возможное создание proxy и graceful shutdown.

На Senior-уровне важно помнить не список callback-ов, а границы: когда объект уже создан, когда зависимости уже внедрены, когда AOP proxy ещё не появился, когда bean уже можно использовать извне и кто отвечает за закрытие ресурсов.

Версия в этой заметке: Spring Framework 6.x/7.x и Spring Boot 3.x/4.x. Базовый lifecycle почти не изменился; отличия 2026 года больше вокруг Boot 4 / Framework 7, Java 25, AOT/native и более строгого отношения к circular dependencies.

## Mental model

Представь не «жизненный цикл объекта», а сборочную линию на заводе.

Сначала есть чертёж машины — это `BeanDefinition`. Машины ещё нет, но уже известно: какой класс собрать, какой scope, какие зависимости, какие init/destroy методы, lazy или нет.

Потом технологи могут поменять чертежи до сборки — это `BeanFactoryPostProcessor` и `BeanDefinitionRegistryPostProcessor`. Они работают не с готовыми объектами, а с инструкциями сборки.

Дальше конвейер создаёт кузов — вызывается constructor или factory method. Потом к кузову подключают проводку — dependency injection. Затем инспекторы ставят служебные отметки: `Aware` callbacks, `@PostConstruct`, `InitializingBean`, custom init method. После этого машину могут покрыть бронёй — AOP proxy через `BeanPostProcessor` после инициализации. В шоурум клиентам обычно уезжает уже не голый target object, а proxy.

Где метафора ломается так же, как реальный Spring:

- если ты заводишь двигатель прямо во время сборки, машина может уехать до финальной проверки — это side effects в constructor или `@PostConstruct`;

- если ты ждёшь броню на этапе `@PostConstruct`, её ещё может не быть — AOP proxy обычно создаётся после initialization callback-ов;

- если машина сделана как prototype, завод собрал её и отдал, но не следит за утилизацией — destroy callbacks для prototype не вызываются автоматически;

- если два чертежа требуют друг друга как обязательные детали в constructor, конвейер не может начать сборку — constructor circular dependency;

- если один инспектор слишком рано просит готовую машину, он может вытащить её с конвейера до установки всех остальных инспекторов — premature bean initialization внутри `BeanPostProcessor`/`BeanFactoryPostProcessor`.

## Как это работает внутри

Spring lifecycle удобно держать в голове как три разных слоя:

1. `BeanDefinition` — метаданные: что создать и как настроить.

2. Bean instance — настоящий Java-объект, созданный через constructor или factory method.

3. Exposed bean — то, что получает другой код из container; часто это уже proxy, а не исходный target object.

Главная ошибка — смешивать эти слои. Например, `BeanFactoryPostProcessor` работает с `BeanDefinition`, а не с готовыми объектами. `BeanPostProcessor` работает уже с объектами. AOP proxy — это не «сам bean внутри», а объект, который контейнер отдаёт наружу вместо target.

Общий startup flow для singleton beans выглядит так:

```mermaid

flowchart TD

    A[Load configuration metadata] --> B[Register BeanDefinitions]

    B --> C[BeanDefinitionRegistryPostProcessor]

    C --> D[BeanFactoryPostProcessor]

    D --> E[Register BeanPostProcessors]

    E --> F[Instantiate non-lazy singleton beans]

    F --> G[Populate dependencies]

    G --> H[Aware callbacks]

    H --> I[BeanPostProcessor before initialization]

    I --> J[@PostConstruct]

    J --> K[InitializingBean.afterPropertiesSet]

    K --> L[custom init method]

    L --> M[BeanPostProcessor after initialization]

    M --> N[AOP proxy may be created]

    N --> O[SmartInitializingSingleton]

    O --> P[Application events / runners / SmartLifecycle]

    P --> Q[Application ready]

    Q --> R[Context close]

    R --> S[@PreDestroy / DisposableBean / custom destroy]

```

Более точно по этапам.

Сначала Spring читает configuration metadata: `@Configuration`, `@ComponentScan`, `@Bean`, auto-configuration, XML, programmatic registration. Результат — набор `BeanDefinition`. На этом этапе бизнес-объектов ещё нет.

Дальше запускаются `BeanDefinitionRegistryPostProcessor`. Они могут добавлять, удалять или менять `BeanDefinition` до обычных `BeanFactoryPostProcessor`. Типичный пример на уровне framework — механизмы, которые регистрируют дополнительные bean definitions после анализа конфигурации.

Потом запускаются `BeanFactoryPostProcessor`. Они меняют свойства bean factory и уже зарегистрированных bean definitions. Классический пример — placeholder/config processing. Важно: на этом этапе нельзя тянуть обычные application beans без крайней необходимости, иначе можно создать их слишком рано.

После этого Spring регистрирует `BeanPostProcessor`. Они будут участвовать в создании каждого bean. AOP auto-proxy creator — тоже `BeanPostProcessor`.

Затем для non-lazy singleton beans начинается создание объектов. Для lazy singleton создание откладывается до первого запроса. Для prototype новый объект создаётся каждый раз при запросе.

Упрощённый flow создания одного bean:

```mermaid

sequenceDiagram

    participant C as ApplicationContext

    participant BF as BeanFactory

    participant BPP as BeanPostProcessors

    participant T as Target Bean

    participant P as Proxy if needed



    C->>BF: getBean("orderService")

    BF->>T: instantiate constructor/factory method

    BF->>T: populate dependencies

    BF->>T: Aware callbacks

    BF->>BPP: postProcessBeforeInitialization(target)

    BPP->>T: @PostConstruct via CommonAnnotationBeanPostProcessor

    BF->>T: afterPropertiesSet/custom init

    BF->>BPP: postProcessAfterInitialization(target)

    BPP-->>BF: target or proxy

    BF-->>C: exposed object

```

Внутри создания bean ключевой порядок такой:

1. **Instantiation** — Spring создаёт объект: constructor, static factory method или instance factory method.

2. **Dependency injection** — заполняет constructor arguments, fields, setters, method injection, collection injection.

3. **Aware callbacks** — если bean реализует `BeanNameAware`, `BeanClassLoaderAware`, `BeanFactoryAware`, `ApplicationContextAware` и похожие контракты, Spring передаёт ему инфраструктурные ссылки.

4. **`BeanPostProcessor#postProcessBeforeInitialization`** — здесь обычно срабатывает `@PostConstruct`, потому что его вызывает `CommonAnnotationBeanPostProcessor`.

5. **Initialization callbacks** — `InitializingBean.afterPropertiesSet()` и custom init method из `@Bean(initMethod = "...")`.

6. **`BeanPostProcessor#postProcessAfterInitialization`** — здесь часто создаётся AOP proxy. Поэтому `@Transactional`, `@Cacheable`, `@Async` и custom AOP не должны считаться активными внутри constructor/`@PostConstruct` target object.

7. **Singleton registration** — готовый exposed object попадает в singleton cache.

8. **`SmartInitializingSingleton#afterSingletonsInstantiated`** — вызывается после создания всех non-lazy singleton beans.

9. **Application lifecycle** — `ApplicationRunner`, `CommandLineRunner`, `ApplicationReadyEvent`, `Lifecycle`/`SmartLifecycle`, embedded server readiness и остальная Boot-обвязка.

Отдельно про shutdown:

1. Контекст закрывается: `context.close()`, JVM shutdown hook, graceful shutdown в Boot/Kubernetes.

2. Для singleton beans вызываются destruction callbacks.

3. `DestructionAwareBeanPostProcessor` может выполнить `@PreDestroy`.

4. Потом вызывается `DisposableBean.destroy()`.

5. Потом custom destroy method из `@Bean(destroyMethod = "...")`, если он задан.

6. Для `prototype` beans Spring не делает автоматический destroy после выдачи объекта наружу.

Разница по scope:

| Scope        |                                 Когда создаётся | Кто вызывает init | Кто вызывает destroy | Senior-нюанс                                             |
| ------------ | ----------------------------------------------: | ----------------: | -------------------: | -------------------------------------------------------- |
| `singleton`  |                Обычно при startup, если не lazy |            Spring |               Spring | Основной production case; может быть proxy вместо target |
| `prototype`  | При каждом `getBean`/`ObjectProvider#getObject` |            Spring |     Обычно не Spring | Ресурсы закрываешь сам                                   |
| `request`    |                                 На HTTP request |  Spring web scope |     Spring web scope | Нужно учитывать thread/request context                   |
| `session`    |                                 На HTTP session |  Spring web scope |     Spring web scope | Осторожно с памятью и сериализацией                      |
| custom scope |                По правилам scope implementation |   scope/container |      scope/container | Нужно явно понимать ownership                            |

Разница между Spring Framework и Spring Boot:

| Механизм            | Spring Framework                                                 | Spring Boot                                                                                         |
| ------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| IoC lifecycle       | Core-механизм: `ApplicationContext`, `BeanFactory`, BPP/BFPP     | Использует тот же механизм                                                                          |
| Auto-configuration  | Не обязательна                                                   | Активно регистрирует bean definitions через auto-config                                             |
| Startup hooks       | Есть context events и lifecycle interfaces                       | Добавляет `ApplicationRunner`, `CommandLineRunner`, readiness/liveness, graceful shutdown           |
| Circular references | Framework может пытаться разрешать некоторые setter/field cycles | Boot по умолчанию запрещает circular references через `spring.main.allow-circular-references=false` |
| AOT/native          | Есть поддержка runtime hints и AOT hooks                         | Boot делает это практичным для приложений                                                           |

Важная связка с [[06_Spring_Enterprise/Spring AOP|Spring AOP]]: proxy обычно создаётся после initialization callback-ов. Поэтому метод, вызванный из `@PostConstruct`, не проходит через transactional/cache/security/retry proxy. Это не «Spring сломался», а обычное следствие порядка lifecycle.

Важная связка с [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]: auto-configuration — это не магическое создание объектов «где-то сбоку», а регистрация `BeanDefinition` по условиям (`@Conditional...`) до фазы создания singleton beans.

Важная связка с [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]]: `@Transactional` работает через proxy/interceptor, значит транзакционная семантика появляется только после того, как bean обёрнут и вызван извне через exposed proxy.

## Senior answer (30-60 секунд на собесе)

Spring Bean Lifecycle — это последовательность, в которой Spring регистрирует описание bean, создаёт объект, внедряет зависимости, вызывает lifecycle callbacks, пропускает объект через `BeanPostProcessor`, возможно оборачивает его в AOP proxy и затем корректно уничтожает при закрытии context.

В production это нужно, чтобы понимать, почему `@Transactional` не работает в `@PostConstruct`, почему side effects в constructor опасны, почему circular dependencies ломают startup, почему prototype beans не закрываются автоматически и почему readiness приложения не равен «мой bean уже создался».

Внутри сначала работают processors над metadata (`BeanFactoryPostProcessor`), потом создаются singleton beans, заполняются зависимости, вызываются `Aware`, `@PostConstruct`, `afterPropertiesSet`, custom init, затем `BeanPostProcessor#postProcessAfterInitialization`, где часто создаётся proxy.

Ломается на ранней инициализации, self-invocation, premature bean access из processors, circular dependencies, неверном scope и ожидании destroy для prototype. Trade-off Spring lifecycle в том, что он даёт мощную инфраструктуру и расширяемость, но делает поведение неявным и чувствительным к порядку. Не нужно использовать lifecycle callbacks для бизнес-оркестрации, долгих сетевых операций, запуска consumers до readiness и логики, которая должна быть явно видна в application flow.

## Production case

Симптом: после деплоя payment-service иногда начинал обрабатывать Kafka-сообщения раньше, чем приложение становилось ready в Kubernetes. В логах были ошибки вида: часть dependencies уже создана, но cache warmup ещё не завершён; первые сообщения получали timeouts к downstream-сервисам; readiness probe ещё была false, но consumer уже забирал traffic из Kafka.

Код выглядел так:

```java

package demo;



import jakarta.annotation.PostConstruct;

import org.springframework.stereotype.Service;



@Service

class PaymentConsumerStarter {

    private final PaymentConsumer consumer;



    PaymentConsumerStarter(PaymentConsumer consumer) {

        this.consumer = consumer;

    }



    @PostConstruct

    void start() {

        consumer.startPolling();

    }

}



interface PaymentConsumer {

    void startPolling();

}

```

Гипотезы сначала были неправильные: Kafka rebalance, медленный broker, DNS, connection pool, проблема с readiness probe. Проверяли через startup logs, timestamps, `ApplicationReadyEvent`, Kubernetes events и thread dump сразу после старта. В thread dump было видно, что consumer thread уже работает, пока context ещё создаёт singleton beans.

Root cause: внешний side effect был запущен в `@PostConstruct`. Этот callback означает только «конкретный bean получил зависимости и проходит initialization», но не означает «весь application context поднят, все singleton beans готовы, application runners отработали, readiness true, приложение можно нагружать».

Фикс: убрали старт consumer из `@PostConstruct`. Управление жизненным циклом вынесли в `SmartLifecycle`, чтобы Spring сам стартовал и останавливал компонент вместе с context. Для Kafka в реальном проекте лучше использовать lifecycle контейнеров Spring Kafka, но суть та же: запуск внешнего потребления должен быть частью application lifecycle, а не init callback одного bean.

```java

package demo;



import java.util.concurrent.atomic.AtomicBoolean;

import org.springframework.context.SmartLifecycle;

import org.springframework.stereotype.Component;



@Component

class PaymentConsumerLifecycle implements SmartLifecycle {

    private final PaymentConsumer consumer;

    private final AtomicBoolean running = new AtomicBoolean(false);



    PaymentConsumerLifecycle(PaymentConsumer consumer) {

        this.consumer = consumer;

    }



    @Override

    public void start() {

        if (running.compareAndSet(false, true)) {

            consumer.startPolling();

        }

    }



    @Override

    public void stop() {

        if (running.compareAndSet(true, false)) {

            consumer.stopPolling();

        }

    }



    @Override

    public boolean isRunning() {

        return running.get();

    }



    @Override

    public int getPhase() {

        return 100;

    }

}



interface PaymentConsumer {

    void startPolling();

    void stopPolling();

}

```

Как предотвратили повтор:

- запретили сетевые side effects в constructors и `@PostConstruct` на code review;

- добавили startup smoke test, который проверяет, что consumer не стартует до application lifecycle phase;

- вынесли external consumers в управляемые lifecycle components;

- добавили shutdown test: consumer обязан прекратить polling до закрытия connection pools;

- договорились: `@PostConstruct` можно использовать для локальной валидации state, но не для запуска traffic.

## Что упускают на Middle, но обязаны знать на Senior

1. **`BeanDefinition` и bean instance — разные сущности.**

   Middle часто говорит: «Spring создал bean». Senior уточняет: сначала Spring регистрирует metadata, потом processors могут менять metadata, потом создаётся object, потом exposed object может стать proxy.

2. **`BeanFactoryPostProcessor` и `BeanPostProcessor` работают на разных фазах.**

   Первый меняет factory/definitions до создания application beans. Второй обрабатывает уже созданные bean instances. Если `BeanPostProcessor` сам тянет application bean в constructor, можно получить premature initialization и пропуск части processors.

3. **`@PostConstruct` — не сигнал готовности приложения.**

   Это callback одного bean до полного завершения context startup. В нём нельзя стартовать Kafka consumers, schedulers, polling loops и тяжёлые remote calls, если эти действия означают приём production traffic.

4. **AOP proxy обычно появляется после initialization callbacks.**

   `@Transactional`/`@Cacheable`/`@Async` внутри `@PostConstruct` или через `this.method()` не дают ожидаемой семантики. Senior обязан связать lifecycle с [[06_Spring_Enterprise/Spring AOP|Spring AOP]] и [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]].

5. **Prototype lifecycle не симметричен singleton lifecycle.**

   Spring создаёт и инициализирует prototype, но после выдачи наружу не управляет его destruction. Если prototype держит file/socket/session/native resource — закрытие на тебе.

6. **Circular dependency resolution — не бесплатная магия.**

   Constructor cycle неразрешим. Setter/field cycle в Framework может работать через early singleton exposure, но это риск получить partially initialized bean или raw target вместо proxy. В Boot это обычно запрещено настройкой по умолчанию.

7. **`@Configuration(proxyBeanMethods = false)` меняет семантику вызовов `@Bean` методов.**

   В full configuration mode вызов одного `@Bean` метода из другого проходит через CGLIB-enhanced configuration class и возвращает managed singleton. В lite mode прямой Java-вызов может создать новый объект, если ты вызываешь factory method руками. Это lifecycle-баг, который выглядит как «почему у меня два singleton-а».

## Типичные ошибки и антипаттерны

### 1. Запуск внешней работы в constructor или `@PostConstruct`

Плохо:

```java

package demo;



import jakarta.annotation.PostConstruct;

import org.springframework.stereotype.Service;



@Service

class ReportWarmupService {

    private final RemoteReportClient client;



    ReportWarmupService(RemoteReportClient client) {

        this.client = client;

    }



    @PostConstruct

    void warmup() {

        client.loadHeavyReport();

    }

}



interface RemoteReportClient {

    String loadHeavyReport();

}

```

Почему ломается: startup приложения становится зависимым от remote service. Один медленный downstream может завалить pod startup, вызвать restart loop или задержать rolling deployment. Ещё хуже — если метод запускает traffic до readiness.

Лучше: локальная валидация в `@PostConstruct`, тяжёлые действия — после готовности приложения или отдельным lifecycle-компонентом.

```java

package demo;



import org.springframework.boot.context.event.ApplicationReadyEvent;

import org.springframework.context.event.EventListener;

import org.springframework.stereotype.Component;



@Component

class ReportWarmupOnReady {

    private final RemoteReportClient client;



    ReportWarmupOnReady(RemoteReportClient client) {

        this.client = client;

    }



    @EventListener(ApplicationReadyEvent.class)

    void warmup() {

        client.loadHeavyReport();

    }

}



interface RemoteReportClient {

    String loadHeavyReport();

}

```

Даже этот вариант не всегда идеален: если warmup долгий или необязательный, лучше делать его async с backoff и отдельной метрикой, а не блокировать readiness.

### 2. Ожидание `@Transactional` внутри `@PostConstruct`

Плохо:

```java

package demo;



import jakarta.annotation.PostConstruct;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class DictionaryLoader {

    @PostConstruct

    void init() {

        loadDictionary();

    }



    @Transactional

    public void loadDictionary() {

        // insert rows

    }

}

```

Почему ломается: `init()` вызывается на target object во время initialization. Вызов `loadDictionary()` идёт через `this`, а не через proxy. Плюс AOP proxy обычно создаётся после initialization. В итоге транзакции может не быть.

Лучше: вынести transactional method в отдельный bean и вызвать его после готовности приложения.

```java

package demo;



import org.springframework.boot.context.event.ApplicationReadyEvent;

import org.springframework.context.event.EventListener;

import org.springframework.stereotype.Component;

import org.springframework.stereotype.Service;

import org.springframework.transaction.annotation.Transactional;



@Service

class DictionaryService {

    @Transactional

    public void loadDictionary() {

        // insert rows

    }

}



@Component

class DictionaryLoaderOnReady {

    private final DictionaryService dictionaryService;



    DictionaryLoaderOnReady(DictionaryService dictionaryService) {

        this.dictionaryService = dictionaryService;

    }



    @EventListener(ApplicationReadyEvent.class)

    void init() {

        dictionaryService.loadDictionary();

    }

}

```

### 3. Надежда на `@PreDestroy` у prototype bean

Плохо:

```java

package demo;



import jakarta.annotation.PreDestroy;

import org.springframework.beans.factory.config.ConfigurableBeanFactory;

import org.springframework.context.annotation.Scope;

import org.springframework.stereotype.Component;



@Component

@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)

class ExportSession {

    void upload() {

        // use connection

    }



    @PreDestroy

    void close() {

        // close connection

    }

}

```

Почему ломается: Spring создаст и инициализирует prototype, но после выдачи наружу не будет автоматически отслеживать момент, когда его нужно уничтожить. `@PreDestroy` обычно не вызовется.

Лучше: не делать resource-owning prototype без явного ownership. Используй `AutoCloseable` и закрывай явно.

```java

package demo;



import org.springframework.beans.factory.ObjectProvider;

import org.springframework.stereotype.Service;



@Service

class ExportService {

    private final ObjectProvider<ExportSession> sessions;



    ExportService(ObjectProvider<ExportSession> sessions) {

        this.sessions = sessions;

    }



    void export() throws Exception {

        try (ExportSession session = sessions.getObject()) {

            session.upload();

        }

    }

}



class ExportSession implements AutoCloseable {

    void upload() {

        // use connection

    }



    @Override

    public void close() {

        // close connection

    }

}

```

### 4. BeanPostProcessor, который сам преждевременно создаёт application bean

Плохо:

```java

package demo;



import org.springframework.beans.BeansException;

import org.springframework.beans.factory.config.BeanPostProcessor;

import org.springframework.stereotype.Component;



@Component

class AuditBeanPostProcessor implements BeanPostProcessor {

    private final AuditService auditService;



    AuditBeanPostProcessor(AuditService auditService) {

        this.auditService = auditService;

    }



    @Override

    public Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {

        auditService.register(beanName);

        return bean;

    }

}



interface AuditService {

    void register(String beanName);

}

```

Почему ломается: `BeanPostProcessor` создаётся очень рано. Если он тянет обычный application service, этот service может быть создан до регистрации всех processors и не получить AOP proxy или другую post-processing логику.

Лучше: не завязывать BPP на application service. Если очень нужно — использовать lazy lookup и понимать последствия.

```java

package demo;



import org.springframework.beans.BeansException;

import org.springframework.beans.factory.ObjectProvider;

import org.springframework.beans.factory.config.BeanPostProcessor;

import org.springframework.stereotype.Component;



@Component

class AuditBeanPostProcessor implements BeanPostProcessor {

    private final ObjectProvider<AuditService> auditService;



    AuditBeanPostProcessor(ObjectProvider<AuditService> auditService) {

        this.auditService = auditService;

    }



    @Override

    public Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {

        auditService.ifAvailable(service -> service.register(beanName));

        return bean;

    }

}



interface AuditService {

    void register(String beanName);

}

```

Этот вариант всё ещё требует осторожности. Часто правильнее сделать listener после startup, а не BPP.

### 5. Ручной вызов `@Bean` method в lite configuration mode

Плохо:

```java

package demo;



import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;



@Configuration(proxyBeanMethods = false)

class ClientConfig {

    @Bean

    HttpClient httpClient() {

        return new HttpClient();

    }



    @Bean

    PaymentClient paymentClient() {

        return new PaymentClient(httpClient());

    }

}



class HttpClient {

}



class PaymentClient {

    PaymentClient(HttpClient httpClient) {

    }

}

```

Почему ломается: при `proxyBeanMethods = false` вызов `httpClient()` внутри `paymentClient()` — обычный Java-вызов factory method. Он может создать новый объект вместо получения managed singleton из container.

Лучше: передавать dependency параметром `@Bean` метода. Тогда Spring сам подставит managed bean.

```java

package demo;



import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;



@Configuration(proxyBeanMethods = false)

class ClientConfig {

    @Bean

    HttpClient httpClient() {

        return new HttpClient();

    }



    @Bean

    PaymentClient paymentClient(HttpClient httpClient) {

        return new PaymentClient(httpClient);

    }

}



class HttpClient {

}



class PaymentClient {

    PaymentClient(HttpClient httpClient) {

    }

}

```

## Практика руками

1. **Собери lifecycle logger.**

   Создай Spring Boot app и один bean, который реализует `BeanNameAware`, `InitializingBean`, `DisposableBean`, имеет `@PostConstruct`, `@PreDestroy`, custom `initMethod`, custom `destroyMethod`. Добавь свой `BeanPostProcessor`, который логирует before/after initialization. Проверяемый результат: один лог с точным порядком callback-ов.

2. **Докажи, что `@Transactional` не работает в `@PostConstruct`.**

   В `@PostConstruct` вызови метод с `@Transactional` и внутри выведи `TransactionSynchronizationManager.isActualTransactionActive()`. Потом вынеси метод в другой bean и вызови через `ApplicationReadyEvent`. Проверяемый результат: в первом случае `false`, во втором — `true`.

3. **Проверь singleton vs prototype destroy.**

   Сделай singleton bean и prototype bean с `@PreDestroy`. Закрой `ApplicationContext`. Проверяемый результат: singleton destroy callback вызвался, prototype — нет, если ты не закрыл его вручную.

4. **Поймай момент появления AOP proxy.**

   Создай `@Transactional` service и `BeanPostProcessor`, который печатает `bean.getClass()` before/after initialization. Проверяемый результат: до after initialization виден target class, после — proxy class, если AOP включён и pointcut подходит.

5. **Сломай circular dependency и почини архитектурно.**

   Создай `A(B b)` и `B(A a)` через constructor injection. Получи startup error. Потом вынеси общую логику в `C`, чтобы `A` и `B` зависели от `C`, а не друг от друга. Проверяемый результат: приложение стартует без `allow-circular-references`.

## Interview questions

1. Расскажи полный lifecycle singleton bean от `BeanDefinition` до destroy callback.

   Follow-up: где в этом порядке появляется AOP proxy?

2. Чем `BeanFactoryPostProcessor` отличается от `BeanPostProcessor`?

   Follow-up: почему из `BeanFactoryPostProcessor` опасно доставать обычные application beans?

3. В каком порядке вызываются `@PostConstruct`, `InitializingBean.afterPropertiesSet()` и custom `initMethod`?

   Follow-up: какая инфраструктура вызывает `@PostConstruct`?

4. Почему `@Transactional` не работает при вызове из `@PostConstruct`?

   Follow-up: это проблема lifecycle, AOP или self-invocation?

5. Что Spring делает с prototype bean после `getBean()`?

   Follow-up: кто обязан закрыть socket/file/connection, если prototype владеет ресурсом?

6. Почему constructor circular dependency неразрешим, а setter circular dependency иногда может быть разрешён?

   Follow-up: какой риск появляется, если в цикле участвует bean, который должен быть proxied?

7. Что изменится, если поставить `@Configuration(proxyBeanMethods = false)` и один `@Bean` метод вызовет другой напрямую?

   Follow-up: почему параметр метода безопаснее прямого вызова factory method?

## Шпаргалка на 30 секунд

- Lifecycle: `BeanDefinition` → factory processors → bean instance → DI → `Aware` → BPP before → `@PostConstruct` → `afterPropertiesSet` → custom init → BPP after → proxy → ready → destroy.

- `@PostConstruct` — не readiness приложения и не место для запуска traffic.

- AOP proxy обычно появляется после init callbacks; `@Transactional` в `@PostConstruct`/`this.method()` не работает как ожидается.

- `BeanFactoryPostProcessor` работает с metadata, `BeanPostProcessor` — с объектами.

- Singleton destroy управляется Spring; prototype destroy обычно не управляется Spring.

- Circular dependencies и premature initialization — Senior-level причины странных startup/proxy bugs.

## Что почитать дальше

1. [Spring Framework Reference — Customizing the Nature of a Bean](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html) — lifecycle callbacks: `InitializingBean`, `DisposableBean`, init/destroy methods, `@PostConstruct`, `@PreDestroy`.

2. [Spring Framework Reference — Container Extension Points](https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html) — разница между `BeanPostProcessor`, `BeanFactoryPostProcessor` и тем, почему они критичны для lifecycle.

3. [Spring Framework Reference — Dependencies and Configuration in Detail](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html) — circular dependencies, constructor injection и реальные ограничения dependency resolution.

4. [Spring Boot Reference — SpringApplication](https://docs.spring.io/spring-boot/reference/features/spring-application.html) — Boot-level startup, events, runners и связь bean lifecycle с жизненным циклом приложения.

## Недостающие смежные темы

- [[06_Spring_Enterprise/Spring AOP|Spring AOP]] — нужен, чтобы понимать, почему proxy появляется после init callback-ов и почему self-invocation ломает `@Transactional`/`@Cacheable`.

- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]] — auto-config регистрирует bean definitions и условия до создания singleton beans.

- [[06_Spring_Enterprise/Spring Transactions|Spring Transactions]] — главный production-пример того, как lifecycle и proxy влияют на поведение метода.

- [[06_Spring_Enterprise/Spring Testing Strategy|Spring Testing Strategy]] — нужен для проверки startup order, context caching, `ApplicationContextRunner`, lifecycle hooks и integration tests.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Probes|Kubernetes Probes]] — рядом с production readiness: bean created не означает pod ready.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — lifecycle-баги часто видны только через startup metrics, logs, thread dump и readiness events.
