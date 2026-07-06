---
type: question-bank
status: active
updated: 2026-07-05
---
# Вопросы — AI Engineering

> Отвечай без заметки. После ответа назови механизм, production-пример, failure mode, диагностику и trade-off. Оценка: 0–5 по [[02_Методика_обучения/04 — Оценка прогресса и поддержание формы|рубрике]].

## LLM application fundamentals

1. Чем deterministic service отличается от probabilistic model component?
2. Как определить acceptance criteria до выбора модели?
3. Когда structured output лучше свободного текста?
4. Как version-control prompt, model config и schemas?
5. Чем prompt engineering отличается от context engineering?
6. Когда tool calling лучше RAG?
7. Когда agent loop не нужен и fixed workflow безопаснее?
8. Как ограничить agency, credentials и destructive actions?
9. Какие failure modes создаёт prompt injection?
10. Как обрабатывать модельный output как недоверенный input?

## RAG, embeddings, vector search

11. Когда RAG нужен, а когда достаточно long context или обычного поиска?
12. Как ingestion pipeline влияет на retrieval quality?
13. Как выбрать chunking strategy?
14. Чем dense, sparse и hybrid retrieval отличаются?
15. Как cosine similarity, dot product и distance metric связаны с embeddings?
16. Чем HNSW и IVFFlat отличаются?
17. Зачем reranking и какие latency/cost trade-offs?
18. Как измерять recall@k, precision, MRR и answer groundedness?
19. Как бороться с stale documents и permission-aware retrieval?
20. Как pgvector встроить в transactional PostgreSQL workload без деградации?

## Evals, observability, production

21. Как собрать representative eval dataset и difficult slices?
22. Чем deterministic graders, model graders и human review отличаются?
23. Как защититься от evaluation leakage и overfitting to benchmark?
24. Какие release gates нужны для model/prompt change?
25. Какие метрики отслеживать: quality, latency, tokens, cost, retrieval, tool success?
26. Как trace-ить model calls, retrieval и tool execution?
27. Как проектировать fallback и graceful degradation?
28. Как кэшировать prompts/responses без утечки данных?
29. Какие PII, retention и compliance риски возникают?
30. Как провести canary/shadow rollout и rollback AI feature?

## Java ecosystem

31. Как Spring AI abstractions соотносятся с provider SDK?
32. Когда LangChain4j или Spring AI оправданы, а когда достаточно прямого API?
33. Как blocking model calls взаимодействуют с servlet, virtual threads и WebFlux?
34. Как ограничить concurrency и budget на уровне gateway?
35. Как тестировать tool implementations отдельно от модели?
36. Как спроектировать LLM gateway для multi-provider routing?
37. Как MCP меняет интеграцию tools/resources и какие security boundaries нужны?
38. Как хранить conversation state и когда memory вредна?
39. Как обеспечить tenant isolation в RAG и tools?
40. Разбери incident: качество резко упало после смены embedding model.

## Как закрывать слабый вопрос

1. Дай нулевой ответ вслух.
2. Открой связанную заметку и official docs.
3. Сделай минимальный код/case.
4. Повтори ответ через 1–3 дня.
5. Закрой ошибку только после двух успешных воспроизведений.
