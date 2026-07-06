---
type: skill
area: Databases
level: senior
status: learning
priority: P1
updated: 2026-07-05
last_verified: 2026-07-05
---

# Elasticsearch и OpenSearch

## TL;DR

Elasticsearch/OpenSearch — distributed search engines поверх Apache Lucene. Их используют для полнотекстового поиска, аналитики и log/search workloads, но не как автоматическую замену транзакционной БД.

Senior-уровень — понимать inverted index, mappings/analyzers, shards/replicas, near-real-time refresh, segment merge, relevance, consistency и operational cost.

## Mental model

Документ проходит pipeline:

```text
JSON document
→ mapping
→ analyzer: character filters → tokenizer → token filters
→ terms
→ inverted index / doc values
→ immutable Lucene segments
→ refresh makes segment searchable
→ merge consolidates segments
```

## Ключевые механизмы

### Mapping

Mapping задаёт типы полей и способ индексации. Ошибочный dynamic mapping может навсегда создать неподходящий тип, поэтому production index обычно проектируют через templates.

- `text` — анализируется для полнотекстового поиска;
- `keyword` — точное значение, фильтрация, sorting, aggregations;
- numeric/date/boolean — специализированное хранение;
- nested — отдельные Lucene documents для массивов объектов.

### Inverted index и doc values

Inverted index отвечает на вопрос «в каких документах встречается term». Doc values — column-oriented представление для sorting и aggregations.

### Shards и replicas

Primary shard определяет partition данных. Replica повышает availability и read capacity. Слишком много мелких shards увеличивает heap, cluster state, file descriptors и merge overhead; слишком крупные shards усложняют recovery.

### Near real time

Успешный index request не означает мгновенную видимость в search. Документ становится searchable после refresh. `refresh=wait_for` может быть полезен точечно, но массовое принудительное refresh снижает throughput.

### Query и filter context

- query context вычисляет relevance score;
- filter context проверяет условие, обычно кэшируемо и дешевле.

BM25 — стандартная модель relevance; её нельзя оценивать только по «похожести результата». Нужен набор запросов, judgments и metrics.

## Elasticsearch vs OpenSearch

OpenSearch возник как отдельный open-source fork и развивает собственный API/ecosystem. На уровне базовых Lucene-механизмов продукты похожи, но версии, plugins, security, clients и managed services расходятся. Перед миграцией проверяй compatibility matrix, а не только REST endpoints.

## Архитектурные решения

### Когда подходит

- полнотекстовый поиск;
- faceted search и aggregations;
- observability/log analytics;
- secondary read model;
- autocomplete и relevance ranking.

### Когда не подходит как source of truth

- сложные multi-row ACID invariants;
- финансовый ledger;
- частые relational joins;
- маленькая система, где PostgreSQL FTS покрывает требования;
- workload без команды, способной эксплуатировать cluster.

## Production failure modes

- mapping explosion и высокая cardinality полей;
- unbounded wildcard/regex queries;
- слишком много shards;
- hot shard из-за плохого routing key;
- disk watermark и невозможность allocation;
- merge pressure и IO saturation;
- fielddata на `text`;
- large aggregations и circuit breaker;
- несогласованность с primary DB при dual write;
- reindex без capacity plan.

## Синхронизация с primary DB

Предпочтительно:

```text
DB transaction
→ outbox / CDC
→ durable event stream
→ idempotent indexer
→ search index
```

Search index — rebuildable projection. Нужны versioning, idempotency, replay, dead-letter handling и reconciliation.

## Диагностика

Проверяй:

- cluster health и unassigned shards;
- JVM heap/GC;
- indexing/search latency и rejection;
- merge/refresh time;
- disk watermarks;
- thread pools;
- shard size/skew;
- slow logs;
- query profile;
- indexing lag относительно source of truth.

## Ответ за 30 секунд

Elasticsearch/OpenSearch — distributed Lucene-based search engine с inverted index и near-real-time visibility. Я использую его как специализированный search/read model, проектирую mappings и shard strategy, синхронизирую через outbox/CDC и контролирую relevance, indexing lag, heap, disk и merge pressure.

## Interview questions

1. Чем `text` отличается от `keyword`?
2. Почему search near-real-time, а не real-time?
3. Как выбрать shard count?
4. Что делает analyzer?
5. Как предотвратить dual-write inconsistency?
6. Почему wildcard query может быть дорогим?
7. Как выполнить reindex без downtime?
8. Когда PostgreSQL FTS лучше отдельного cluster?
9. Как измерять search quality?
10. Что проверять при yellow/red cluster health?

## Официальные источники

- Elasticsearch Reference: https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html
- Elasticsearch mapping: https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html
- Elasticsearch shards: https://www.elastic.co/guide/en/elasticsearch/reference/current/scalability.html
- OpenSearch Documentation: https://docs.opensearch.org/latest/
- Apache Lucene: https://lucene.apache.org/core/
