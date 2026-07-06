---
type: skill
area: AI Engineering
level: senior
status: weak
current_score: 1
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - ai-engineering
related:
---

  - "[[14_AI_Engineering/AI Engineering Master Map|AI Engineering Master Map]]"

  - "[[14_AI_Engineering/AI Observability|AI Observability]]"

  - "[[14_AI_Engineering/AI Engineering Master Map|AI Security]]"

  - "[[14_AI_Engineering/AI Engineering Master Map|AI Agents]]"

  - "Model Context Protocol"

  - "[[14_AI_Engineering/AI Engineering Master Map|LLM Evals]]"

  - "[[14_AI_Engineering/AI Engineering Master Map|Prompt Engineering]]"

  - "[[14_AI_Engineering/AI Engineering Master Map|Context Engineering]]"

  - "[[14_AI_Engineering/Spring AI|Spring AI]]"

  - "[[14_AI_Engineering/Spring AI|LangChain4j]]"

  - "Resilience4j"

  - "Redis"

  - "[[12_Observability_Production/OpenTelemetry|OpenTelemetry]]"

  - "Kubernetes Gateway API"

  - "API Gateway"

  - "[[12_Observability_Production/SLI SLO SLA|SLI SLO SLA]]"

  - "[[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]]"

---

# LLM Gateway

## TL;DR

LLM Gateway — это control point между приложениями и model providers.

Он решает не задачу:

```text

спрятать URL OpenAI, Anthropic или Gemini

```

а набор production-задач:

```text

единая authentication

→ tenant and model authorization

→ request normalization

→ model routing

→ quota and budget enforcement

→ retries and fallback

→ streaming proxy

→ safety and data policy

→ usage and cost accounting

→ observability and audit

```

Базовая архитектура:

```text

Client application

→ LLM Gateway

   → policy

   → model registry

   → router

   → provider adapter

→ OpenAI / Anthropic / Gemini / Bedrock / local inference

```

Production-grade gateway должен различать:

```text

logical model alias

provider deployment

actual model snapshot

capability set

data region

service tier

cost policy

```

Пример:

```text

support-fast

→ OpenAI deployment A

→ Anthropic deployment B as compatible fallback

→ local model only for restricted-data tenants

```

Ключевые правила:

1. Приложение запрашивает **logical capability/model alias**, а не hardcoded provider model ID.

2. Fallback разрешается только между заранее eval-tested совместимыми routes.

3. Retry выполняется только для transient failures и с bounded budget.

4. После начала streaming нельзя незаметно переключить provider и повторить ответ.

5. Rate limits providers и внутренние tenant quotas — разные слои.

6. Monetary budget проверяется до запроса и reconciled после фактического usage.

7. Gateway не должен логировать raw prompts/completions по умолчанию.

8. Tool calls и structured outputs требуют capability-aware normalization.

9. Provider response ID, actual model, token usage и finish reason сохраняются.

10. Cache key обязан включать tenant/security scope и model/prompt configuration.

11. Gateway policy не заменяет business authorization внутри tools.

12. OpenAI-compatible facade — полезный transport contract, но не полная semantic abstraction.

13. Cross-region routing должен учитывать data residency, а не только availability.

14. Model/prompt changes выпускаются через evals, shadow и canary.

15. Gateway должен иметь kill switches для provider, model, route, tenant и write-capable toolset.

Senior-принцип:

```text

LLM Gateway централизует transport и policy,

но correctness остаётся ответственностью AI workflow.

```

---

## Mental model

Обычный API Gateway знает:

```text

HTTP method

path

identity

rate limit

upstream

status code

latency

```

LLM Gateway дополнительно должен понимать:

```text

input and output tokens

context window

streaming

tool definitions

tool calls

structured output

reasoning effort

prompt caching

model capability

provider-specific errors

semantic fallback compatibility

cost

safety classification

data residency

```

Запрос:

```json

{

  "model": "support-balanced",

  "messages": [...],

  "tools": [...],

  "stream": true

}

```

не является обычным stateless JSON proxy request.

Gateway может:

1. определить tenant;

2. проверить разрешённую logical model;

3. оценить token budget;

4. выбрать provider deployment;

5. преобразовать canonical request;

6. отправить upstream;

7. транслировать streaming events;

8. нормализовать usage/errors;

9. обновить quota/budget;

10. записать trace и audit metadata.

```mermaid

flowchart LR

  A[Application] --> B[Gateway API]

  B --> C[Identity and Policy]

  C --> D[Token and Budget Admission]

  D --> E[Model Router]

  E --> F[Provider Adapter]

  F --> G[Model Provider]

  G --> H[Normalized Stream or Response]

  H --> I[Usage Reconciliation]

  I --> J[Application]

```

Где mental model ломается:

- одинаковый field name у providers может иметь разную semantics;

- один provider поддерживает strict schema, другой только best-effort JSON;

- token counting может отличаться;

- tool result protocol отличается;

- prompt caching policies различаются;

- model alias может обновиться;

- fallback model может хуже выполнять конкретный prompt;

- provider HTTP 200 может содержать semantic refusal;

- application cancellation не всегда мгновенно отменяет upstream billing.

> [!warning] Senior-формулировка

> LLM Gateway — это policy-aware inference control plane и data plane, а не просто reverse proxy.

---

## Gateway responsibilities

### What belongs in the gateway

```text

provider credentials

tenant authentication

model allowlists

quota/rate limits

request size limits

routing

retry/fallback transport policy

cost accounting

response normalization

streaming relay

telemetry

central redaction policy

provider health

```

### What usually does not belong in the gateway

```text

business prompt construction

domain-specific RAG

conversation semantics

business tool authorization

order/payment state transitions

task-specific eval logic

user-facing answer composition

```

A gateway may host generic guardrails, but domain policy should remain in the application or dedicated policy service.

---

## Deployment models

### Library gateway

Each application includes provider abstraction library.

```text

Application

→ internal Java gateway library

→ providers

```

Benefits:

- low extra network latency;

- type-safe integration;

- simple local development.

Costs:

- credentials in many services;

- duplicated routing/policy;

- upgrades across repositories;

- fragmented observability;

- inconsistent budgets.

Suitable for small organization or initial stage.

---

### Central proxy

```text

Applications

→ central LLM Gateway

→ providers

```

Benefits:

- centralized credentials;

- quotas;

- consistent routing;

- cost allocation;

- audit;

- faster provider migration.

Costs:

- critical dependency;

- extra hop;

- shared blast radius;

- capacity and multi-tenancy complexity;

- API compatibility pressure.

---

### Sidecar

```text

Application Pod

→ local gateway sidecar

→ provider

```

Benefits:

- local network hop;

- per-workload policy;

- credentials separated from app;

- deployment isolation.

Costs:

- many gateway instances;

- distributed usage state;

- config rollout;

- resource overhead;

- more complex token-rate coordination.

---

### Hybrid

```text

local SDK/sidecar

→ regional central gateway

→ provider

```

Local component:

- canonical request;

- context propagation;

- cancellation.

Central gateway:

- secrets;

- quotas;

- routing;

- policy;

- observability.

---

## Control plane and data plane

### Control plane

Stores and distributes:

```text

model registry

provider deployments

capabilities

routing rules

prices

quotas

tenant policies

regions

credentials references

prompt/cache policy

kill switches

```

### Data plane

Processes requests:

```text

authenticate

authorize

admit

route

proxy

stream

normalize

observe

reconcile

```

Separate config authoring from request execution.

---

### Config lifecycle

```text

Git/config store

→ schema validation

→ policy validation

→ staging

→ canary gateway instances

→ production

→ rollback

```

Do not allow arbitrary live config mutation without audit/versioning.

---

## Canonical API

### Options

#### OpenAI-compatible API

Pros:

- broad ecosystem;

- existing SDKs;

- easy migration;

- common chat/embedding surface;

- supported by many gateways.

Cons:

- provider capabilities do not fit perfectly;

- reasoning/tool/cache semantics differ;

- newer provider features lag;

- ambiguous field translation;

- accidental dependence on one provider’s schema.

#### Internal canonical API

Pros:

- designed for company needs;

- explicit capabilities;

- stable logical contract;

- stronger policy fields.

Cons:

- custom SDKs;

- maintenance;

- ecosystem adapters;

- slower adoption.

#### Dual surface

Recommended for mature platforms:

```text

OpenAI-compatible baseline

+

explicit internal capability extensions

+

provider-native passthrough for approved use cases

```

---

## Canonical request model

```java

public record GatewayRequest(

        String modelAlias,

        List<GatewayMessage> messages,

        List<GatewayTool> tools,

        ResponseContract responseContract,

        SamplingOptions sampling,

        RequestBudget budget,

        DataPolicy dataPolicy,

        boolean stream,

        Map<String, String> metadata

) {}

```

Do not expose provider DTOs to business modules.

---

### Request metadata

Safe metadata:

```text

workflow

prompt version

request ID

experiment

risk class

tenant

cost center

```

Do not trust client-supplied metadata for authorization or billing without authenticated mapping.

---

## Model registry

A logical model is not a provider model string.

```yaml

models:

  support-fast:

    capabilities:

      - text

      - tools

      - structured_output

      - streaming

    context_limit: 128000

    risk_class: standard

    routes:

      - deployment: openai-eu-fast

        weight: 80

      - deployment: anthropic-eu-fast

        weight: 20

```

Example values only.

---

### Deployment record

```yaml

deployments:

  openai-eu-fast:

    provider: openai

    model: provider-model-snapshot

    region_policy: eu

    credential_ref: secret://llm/openai/eu

    service_tier: standard

    max_concurrency: 300

    enabled: true

```

Store actual snapshot where provider supports pinned versions.

---

### Capability model

```text

text

vision

audio input

audio output

embeddings

streaming

tools

parallel tools

strict schema

reasoning controls

prompt caching

batch

fine-tuned model

image generation

```

Capability is not boolean only.

Example:

```text

structured_output:

  mode: strict_json_schema

  max_schema_size: ...

```

---

### Semantic compatibility

Two models are fallback-compatible only if they pass the same workflow evals.

Not enough:

```text

both support chat and tools

```

Need:

```text

prompt compatibility

schema success

tool selection

language quality

safety behavior

context limit

latency

cost

```

---

## Authentication

### Client-to-gateway

Options:

```text

mTLS

OAuth 2 client credentials

JWT workload identity

signed internal API key

service mesh identity

```

Map authenticated principal to:

```text

tenant

service

team

environment

cost center

allowed models

quota policy

data policy

```

Do not let clients choose arbitrary tenant header.

---

### Gateway-to-provider

Credentials remain in gateway:

```text

API key

cloud workload identity

managed identity

AWS IAM role

service account

```

Applications should not receive provider credentials.

---

### Secret rotation

Requirements:

- provider credentials stored in secret manager;

- short-lived cloud credentials where possible;

- rotation without gateway restart;

- active/next credential overlap;

- audit;

- no secrets in config/logs/traces;

- provider-specific key isolation.

---

## Authorization

Policy dimensions:

```text

service

tenant

environment

logical model

provider

region

modality

tool support

max context

max output

data classification

```

Example:

```text

internal-code assistant

→ approved providers only

→ no prompt retention

→ region EU

→ tools allowed

```

---

### Model allowlist

Never expose:

```text

any provider model requested by arbitrary string

```

Use:

```text

logical alias allowlist

```

Provider-native passthrough requires explicit permission.

---

## Data policy

Request classification:

```text

PUBLIC

INTERNAL

CONFIDENTIAL

RESTRICTED

```

Policy chooses routes:

```text

PUBLIC

→ any approved provider



CONFIDENTIAL

→ no-training/no-retention contracts and approved region



RESTRICTED

→ private/self-hosted route only

```

Classification should come from trusted workflow config plus input detectors, not user declaration alone.

---

### Residency

Routing must respect:

```text

processing region

storage/log region

cross-region provider behavior

support access

backup location

```

Cross-region inference can improve throughput, but it can move prompt processing across regions. For example, AWS Bedrock distinguishes geography-bounded and global cross-region profiles; these choices have different residency properties.

Availability policy must not silently override compliance.

---

## Admission control

Before provider call:

```text

identity valid

model allowed

request size allowed

estimated tokens fit

tenant RPM/TPM available

concurrency slot available

budget available

provider route healthy

```

Rejected request should have normalized reason.

---

### Token estimation

Estimate:

```text

system/messages

tool schemas

images/audio approximation

expected output

provider formatting overhead

```

Exact provider token usage may only be known after call.

Admission uses estimate with safety margin.

---

### Context window validation

```text

estimated input

+ reserved output

<= route context limit

```

If too large:

- reject;

- compact;

- select larger context route;

- remove optional tools/context;

- never silently truncate critical instructions.

Gateway may offer error details, but workflow owns compaction semantics.

---

## Rate limiting

### Provider limits

Providers may limit:

```text

requests per minute

input/output tokens per minute

concurrency

daily quota

batch queue

model-specific capacity

```

### Internal limits

Gateway enforces:

```text

tenant

service

user/team

model alias

environment

cost center

```

These are independent.

---

### Token bucket

Requests consume:

```text

request token

estimated input tokens

reserved output tokens

```

After completion reconcile actual usage.

Distributed limits can use Redis or centralized quota service.

---

### Reservation

Before call:

```text

reserve estimated maximum cost/tokens

```

After call:

```text

actual usage

→ release unused reservation

or charge overage under policy

```

Prevents parallel requests from all seeing remaining budget.

---

### Rate-limit response

Canonical:

```json

{

  "error": {

    "code": "GATEWAY_RATE_LIMITED",

    "retryable": true,

    "retryAfterMs": 1250,

    "scope": "TENANT_TPM"

  }

}

```

Do not leak provider account-level quota internals to clients unnecessarily.

---

## Budgets and chargeback

Budgets:

```text

tenant monthly

team monthly

application daily

workflow per request

user optional

```

Track:

```text

estimated cost

actual cost

reserved cost

committed cost

```

---

### Pricing registry

```yaml

pricing:

  provider-model-snapshot:

    effective_from: 2026-07-01

    input_per_million: ...

    cached_input_per_million: ...

    output_per_million: ...

```

Prices change. Store version and effective date.

Never hardcode current internet price in application code.

---

### Cost policy

```text

soft budget

→ alert and continue



hard budget

→ reject or downgrade



emergency budget

→ only approved workflows

```

Automatic downgrade must be eval-tested.

---

## Routing

### Static routing

```text

support-fast → deployment A

```

Simple and predictable.

---

### Weighted routing

```text

A 90%

B 10%

```

Uses:

- canary;

- load distribution;

- provider diversification.

Stable assignment by:

```text

conversation ID

tenant

experiment key

```

Do not switch model randomly between turns in one conversation unless workflow supports it.

---

### Latency routing

Select route based on:

```text

EWMA latency

queue depth

recent health

region

```

Risk:

- fastest model may have different quality;

- feedback loops;

- route flapping.

Use hysteresis and minimum sample sizes.

---

### Cost routing

Choose least expensive route meeting:

```text

capability

quality threshold

latency SLA

data policy

```

Quality threshold must come from evals.

---

### Capability routing

Example:

```text

contains image

→ vision route



requires strict schema

→ schema-capable route



requires tools

→ tool-capable route



restricted data

→ private route

```

---

### Risk-based routing

```text

low-risk summarization

→ smaller model



financial/legal high risk

→ strong model + human review

```

Risk is workflow property, not inferred solely by gateway from text.

---

### Sticky routing

Conversation sticks to:

```text

model family

prompt contract

provider deployment

```

Benefits:

- consistent tool semantics;

- cache locality;

- less behavioral drift.

Failover can break stickiness; record it.

---

## Load balancing

Across identical deployments:

```text

round robin

least requests

weighted

latency-aware

capacity-aware

```

Need shared state for multi-replica gateway if provider limits are account/global.

LiteLLM documents shared RPM/TPM tracking through Redis for multi-instance proxy deployments; similar coordination is required in any distributed implementation.

---

## Health model

A route can be:

```text

HEALTHY

DEGRADED

COOLDOWN

DISABLED

DRAINING

```

Signals:

- connection failures;

- provider 429;

- provider 5xx;

- latency;

- invalid responses;

- quota exhausted;

- schema failure can be workflow/model compatibility, not endpoint health.

Do not mark provider unhealthy because user prompt triggered policy refusal.

---

## Retries

### Retryable

Usually candidates:

```text

connection reset

timeout before response

429

selected 5xx

temporary provider unavailable

```

### Not automatically retryable

```text

invalid request

authentication failure

content too large

policy refusal

schema semantic failure

tool/business conflict

```

---

### Retry budget

```text

max attempts

max elapsed time

max additional token/cost

deadline remaining

```

Avoid nested retries:

```text

SDK retry

+ gateway retry

+ application retry

```

This can multiply attempts.

Centralize policy or propagate attempt metadata.

---

### Backoff

```text

exponential backoff

+ jitter

+ Retry-After

```

Respect provider rate-limit headers when safe.

OpenAI and Anthropic both document provider-specific rate limits; gateway should normalize behavior but retain provider details internally for capacity planning.

---

## Fallback

### Transport fallback

Provider/deployment unavailable before useful response.

Potentially safe if alternate route is compatible.

### Semantic fallback

Primary returns:

- policy refusal;

- invalid schema;

- low confidence;

- bad evaluation signal.

This is workflow-specific and usually belongs outside generic gateway.

---

### Fallback chain

```yaml

routes:

  - deployment: primary-a

  - deployment: primary-b-same-model

  - deployment: alternate-model-eval-compatible

```

Prefer:

1. same model, another deployment/region;

2. same family/version;

3. alternate model only after eval.

---

### Fallback limitations

Fallback can change:

- tokenization;

- context limit;

- tools;

- JSON schema behavior;

- safety;

- language;

- output length;

- price;

- data region.

Record:

```text

fallback reason

source route

target route

attempt

```

---

### No fallback after visible streaming

Once client received output:

```text

cannot safely restart with another model

```

Options:

- terminate stream with explicit error;

- application retries new request;

- buffer full output before exposing it, losing streaming benefit.

---

## Timeouts and deadlines

Separate:

```text

gateway queue timeout

provider connect timeout

time to first token timeout

stream idle timeout

total model deadline

tool-independent workflow deadline

```

Client deadline should propagate downstream.

Do not start retry if remaining deadline cannot support it.

---

## Circuit breaker

Per deployment/provider/model:

```text

closed

open

half-open

```

Breaker signals should distinguish:

```text

transport error

quota exhaustion

provider overload

client invalid requests

```

Client 400 must not trip provider breaker.

---

## Bulkheads

Separate capacity:

```text

interactive chat

agents

batch

embeddings

high-context

image/audio

```

One long agent request should not exhaust low-latency chat workers.

---

## Queues and priority

Priority classes:

```text

interactive

business-critical

background

batch/flex

```

OpenAI documents service tiers such as priority/flex processing for distinct latency/cost trade-offs; gateway can expose internal priority classes without leaking provider-specific tier names to every client.

Queue must enforce:

- deadline;

- max depth;

- fairness;

- tenant isolation;

- cancellation;

- reservation expiry.

---

## Streaming

### Requirements

Gateway must relay:

```text

headers

content deltas

tool call deltas

usage events

finish reason

provider errors

heartbeat where appropriate

```

Transport options:

```text

SSE

chunked HTTP

WebSocket

gRPC streaming

```

---

### Backpressure

If client is slow:

- bound buffer;

- pause upstream if protocol/client permits;

- cancel on overflow/disconnect;

- record partial usage;

- avoid unbounded memory.

---

### Cancellation

Client disconnect:

```text

cancel provider request

release concurrency

finalize trace

reconcile known usage

```

Provider may still bill generated tokens before cancellation is processed.

---

### Streaming normalization

Canonical events:

```json

{"type":"response.started"}

{"type":"content.delta","text":"..."}

{"type":"tool_call.delta","id":"...","arguments":"..."}

{"type":"usage","inputTokens":123,"outputTokens":45}

{"type":"response.completed","finishReason":"stop"}

```

Provider adapters map native events.

---

## Structured outputs

Capability levels:

```text

plain text JSON request

JSON mode

schema-guided

strict JSON schema

typed tool result

```

Do not mark all as equivalent.

---

### Gateway validation

Gateway may validate JSON/schema structurally.

Application must validate domain semantics:

```text

amount positive

currency allowed

tenant owns resource

state transition legal

```

---

### Repair

Generic gateway repair retry can be dangerous:

- extra cost;

- model changes meaning;

- hides provider incompatibility.

Prefer workflow-configured bounded repair.

---

## Tool calling

Gateway responsibilities:

- normalize tool definitions if supported;

- enforce tool schema size;

- remove forbidden tools by policy;

- preserve tool call IDs;

- normalize deltas/results;

- observe usage.

Gateway does **not** execute domain tools by default unless it is also the agent/tool runtime.

---

### Tool allowlist

Policy can reject request exposing:

```text

shell

production database write

cloud admin

payment/refund

```

based on workload identity.

Still, actual business authorization occurs at execution.

---

### Provider differences

Providers can differ in:

- parallel tool calls;

- forced tool selection;

- tool result message shape;

- streaming arguments;

- schema support;

- maximum tool count/size.

Adapter must fail explicitly when canonical request cannot be represented safely.

Never silently drop tools.

---

## Prompt caching

Provider prompt caching can reduce latency and input cost for repeated stable prefixes.

OpenAI documents automatic prompt caching for eligible requests; Anthropic documents cache-aware prompt blocks/prefix behavior and rate-limit interactions. Details differ.

Gateway concerns:

```text

stable prefix construction

tenant isolation

provider cache key support

cache observability

model compatibility

prompt version

```

---

### Prefix design

Place stable content first:

```text

system policy

tool schemas

static examples

```

Dynamic content later:

```text

user input

retrieved context

current state

```

But preserve instruction correctness over cache optimization.

---

### Cache key

If gateway adds semantic/response cache:

```text

tenant/security scope

logical model

actual model family

prompt version

tool set

structured output schema

sampling

normalized input

retrieval/source version

```

Missing tenant/policy creates data leak.

---

## Response cache

### Exact cache

Same canonical request key.

Safer for:

```text

public static transformations

deterministic low-risk tasks

```

### Semantic cache

Similar query reuses prior response.

Riskier:

- wrong intent;

- stale facts;

- user-specific context;

- authorization;

- policy changes.

Use only with measured threshold and strict scope.

---

### Do not cache

```text

personal account state

financial/legal dynamic answer

tool action proposal

time-sensitive data

conversation-dependent response

write-capable agent output

```

unless key/invalidation semantics are explicitly correct.

---

## Embeddings endpoint

Gateway may normalize:

```text

embedding input

batch

dimensions

usage

```

Registry must ensure:

```text

logical embedding alias

→ compatible model/revision/dimensions

```

Never fallback to incompatible embedding space for an existing vector index.

---

## Multimodality

Request may contain:

```text

images

audio

files

video references

```

Gateway must enforce:

- MIME;

- size;

- URL allowlist/download policy;

- malware scanning;

- tenant storage policy;

- provider capability;

- data retention;

- timeout/cost.

Avoid arbitrary provider-side URL fetch from user-controlled URL due SSRF/data exposure.

---

## Batch

Batch endpoint:

```text

lower-priority offline requests

```

Gateway handles:

- upload/object storage;

- item IDs;

- callback/polling;

- reconciliation;

- partial failure;

- budget reservation;

- result retention.

Do not send interactive traffic into batch fallback automatically.

---

## Safety and guardrails

Layers:

```text

input size/content checks

data classification

provider moderation/safety

custom guardrails

tool policy

output validation

```

Gateway should expose outcome:

```text

allowed

blocked

redacted

needs_review

provider_refusal

```

Do not normalize all into HTTP 500.

---

### Safety portability

Provider safety categories differ.

Maintain internal taxonomy:

```text

category

severity

action

provider details

```

Do not claim exact equivalence where none exists.

---

## Prompt injection

Gateway can:

- scan for known patterns;

- label untrusted content;

- limit tools;

- enforce egress;

- block secrets.

It cannot solve prompt injection by itself because workflow knows which context is trusted.

Core protection:

```text

least privilege tools

deterministic authorization

sandbox

human approval

```

---

## PII redaction

Possible positions:

```text

before provider

in telemetry only

after output

```

Redacting before provider may destroy task meaning.

Policy should be per workflow/data class.

Do not use irreversible generic regex redaction without measuring false positives/negatives.

---

## Egress policy

Gateway controls provider destinations.

Allowlist:

```text

provider API hosts

regions

certificate requirements

proxy

private endpoints

```

Block arbitrary upstream URL from client.

---

## Network and TLS

Requirements:

- TLS verification;

- certificate rotation;

- proxy support;

- connection pooling;

- HTTP/2 where SDK/provider supports;

- DNS resilience;

- private endpoints where available;

- egress firewall;

- no `trustAll`.

Gateway should not terminate security by disabling upstream TLS verification.

---

## Observability

### Trace

```text

client request

└─ llm.gateway

   ├─ auth

   ├─ admission

   ├─ routing

   ├─ provider attempt 1

   ├─ retry or fallback

   ├─ stream

   └─ usage reconciliation

```

Provider call uses OpenTelemetry GenAI semantic conventions where applicable.

---

### Attributes

Low-cardinality:

```text

logical model

provider

deployment

operation

status

fallback true/false

stream true/false

risk class

```

High-cardinality trace/log:

```text

gateway request ID

provider response ID

tenant ID pseudonymous

prompt version

```

No raw prompt by default.

---

### Metrics

```text

gateway_requests

gateway_duration

gateway_inflight

gateway_queue_duration

gateway_rejections

provider_attempts

provider_errors

provider_429

retries

fallbacks

input_tokens

output_tokens

cached_tokens

estimated_cost

actual_cost

budget_rejections

stream_cancellations

cache_hits

```

---

### Actual model

Capture:

```text

logical alias

selected deployment

requested provider model

actual response model/snapshot

```

Critical for incident attribution.

---

### OpenTelemetry conventions

OpenTelemetry maintains GenAI conventions for model operations and related AI systems. Gateway implementation should isolate evolving semantic conventions behind an internal telemetry adapter, as conventions and stability levels continue to develop.

---

## Audit

Audit records for:

```text

credential changes

routing changes

model access policy

budget changes

kill switches

write-tool exposure

admin API use

```

Invocation audit:

```text

who

tenant/service

logical model

route

data classification

policy decision

cost

trace ID

```

No content unless policy explicitly requires it.

---

## Quality correlation

Gateway cannot determine task correctness, but it should propagate:

```text

workflow

prompt version

experiment

model route

provider IDs

```

Application/eval platform later links outcome.

Avoid optimizing router only for latency/cost without quality feedback.

---

## SLOs

### Gateway SLO

```text

availability excluding upstream?

end-to-end availability?

P95 overhead

stream pass-through latency

admission correctness

usage reconciliation

```

Separate gateway overhead from provider latency.

---

### Example SLIs

```text

gateway-added P95 latency

successful routed requests

provider failover success

token accounting coverage

budget enforcement correctness

stream completion rate

```

---

### Dependency SLO

Provider outages are external, but user-facing SLO still matters.

Dashboards show:

```text

gateway failure

provider failure

all-routes-exhausted

client error

policy rejection

```

---

## Java architecture

### Domain interfaces

```java

public interface LlmGatewayClient {

    GatewayResponse execute(GatewayRequest request);

    Flow.Publisher<GatewayEvent> stream(GatewayRequest request);

}

```

Business application uses logical aliases.

---

### Registry

```java

public record ModelRoute(

        String logicalModel,

        String deploymentId,

        Provider provider,

        String providerModel,

        Set<ModelCapability> capabilities,

        DataRegion region,

        boolean enabled

) {}

```

---

### Router

```java

public interface ModelRouter {

    RoutingDecision route(

            GatewayPrincipal principal,

            GatewayRequest request,

            RoutingContext context

    );

}

```

```java

public record RoutingDecision(

        ModelRoute primary,

        List<ModelRoute> fallbacks,

        String policyVersion,

        String reasonCode

) {}

```

Do not include free-form model reasoning in policy decision.

---

### Provider adapter

```java

public interface ProviderAdapter {



    Provider provider();



    ProviderRequest translate(

            GatewayRequest request,

            ModelRoute route

    );



    GatewayResponse normalize(

            ProviderResponse response,

            ModelRoute route

    );

}

```

Streaming adapter requires event-level translation.

---

### Policy chain

```java

public interface GatewayPolicy {

    PolicyDecision evaluate(GatewayPolicyContext context);

}

```

Policies:

```text

identity

model access

data region

context size

quota

budget

tool allowlist

```

Prefer explicit ordered chain with observation.

---

## Spring Boot gateway

Dependencies conceptually:

```text

Spring WebFlux

Spring Security

Resilience4j

Micrometer/OpenTelemetry

Redis

provider SDKs or Spring AI

PostgreSQL for registry/audit

```

WebFlux is useful for streaming, but blocking provider SDK/tool must not run on event loop.

---

### Controller

```java

@RestController

@RequestMapping("/v1")

public class ChatGatewayController {



    private final GatewayService gatewayService;



    public ChatGatewayController(GatewayService gatewayService) {

        this.gatewayService = gatewayService;

    }



    @PostMapping(

            value = "/responses",

            produces = MediaType.TEXT_EVENT_STREAM_VALUE

    )

    public Flux<ServerSentEvent<GatewayEvent>> stream(

            @AuthenticationPrincipal GatewayPrincipal principal,

            @RequestBody GatewayRequest request

    ) {

        return gatewayService.stream(principal, request)

                .map(event -> ServerSentEvent.builder(event).build());

    }

}

```

Need separate non-stream response media contract.

---

### Service

```java

@Service

public class GatewayService {



    private final AdmissionService admission;

    private final ModelRouter router;

    private final ProviderRegistry providers;

    private final UsageService usage;



    public Flux<GatewayEvent> stream(

            GatewayPrincipal principal,

            GatewayRequest request

    ) {

        Admission reservation = admission.reserve(principal, request);

        RoutingDecision decision = router.route(

                principal,

                request,

                RoutingContext.now()

        );



        return providers.adapter(decision.primary().provider())

                .stream(request, decision.primary())

                .doOnNext(reservation::observe)

                .doOnComplete(reservation::complete)

                .doOnCancel(reservation::cancel)

                .doOnError(reservation::fail);

    }

}

```

Production implementation must handle retry-before-stream and fallback explicitly rather than hiding it in generic Reactor retry.

---

## Spring AI role

Spring AI offers a portable `ChatModel`/`ChatClient` abstraction across providers.

Use cases inside gateway:

- provider adapters;

- normalized chat calls;

- tool/structured output integration;

- Micrometer observations.

But provider-specific options remain necessary.

Do not force every capability through lowest common denominator.

---

### Provider-specific options

Design:

```java

public sealed interface ProviderOptions

        permits OpenAiOptions, AnthropicOptions, GeminiOptions {

}

```

Only approved clients may use provider-native options.

Canonical request should expose portable concepts first.

---

## Resilience4j

Components:

```text

TimeLimiter

Retry

CircuitBreaker

Bulkhead

RateLimiter

```

Order matters.

Example conceptual:

```text

bulkhead

→ time limiter

→ retry

→ circuit breaker metrics

```

Avoid double retry with provider SDK.

Streaming calls need different treatment from single-response calls.

---

## Redis

Uses:

```text

distributed token bucket

concurrency leases

budget reservations cache

route health cooldown

sticky routing

response cache

```

Risks:

- Redis outage;

- split-brain quota;

- expired lease;

- hot key;

- clock;

- Lua script correctness.

Define fail-open/fail-closed per policy:

```text

budget/security → fail closed

noncritical cache → fail open

```

---

## Persistent ledger

PostgreSQL tables:

```text

gateway_request

usage_ledger

budget_reservation

routing_config_version

audit_event

```

Usage ledger supports:

- reconciliation;

- chargeback;

- incident analysis;

- delayed provider usage.

Do not make every token delta synchronous DB write during streaming.

Aggregate and commit final usage/event.

---

## Idempotency

Client retry may duplicate provider request and cost.

Support:

```text

Idempotency-Key

```

Scope:

```text

tenant + endpoint + canonical request identity

```

For non-stream response:

- store in-progress/completed state;

- return same normalized response if safe.

For streaming, replay semantics are complex; often idempotency only prevents duplicate start within a window, not replay entire stream.

---

## Normalized errors

```java

public enum GatewayErrorCode {

    UNAUTHORIZED,

    MODEL_NOT_ALLOWED,

    REQUEST_TOO_LARGE,

    RATE_LIMITED,

    BUDGET_EXCEEDED,

    NO_ROUTE_AVAILABLE,

    PROVIDER_TIMEOUT,

    PROVIDER_UNAVAILABLE,

    INVALID_PROVIDER_RESPONSE,

    STREAM_INTERRUPTED,

    POLICY_BLOCKED

}

```

Preserve internal provider error for logs/traces, not necessarily client.

---

### HTTP mapping

Example:

```text

401 auth

403 model/policy forbidden

413 request too large

422 unsupported capability

429 quota/rate limit

502 invalid/provider upstream

503 no capacity

504 timeout

```

Policy refusal inside successful inference may remain application-level response, not gateway HTTP error.

---

## Fallback state machine

```mermaid

stateDiagram-v2

  [*] --> SelectRoute

  SelectRoute --> Attempt

  Attempt --> Success

  Attempt --> RetrySame: transient and budget

  RetrySame --> Attempt

  Attempt --> Fallback: route unavailable and compatible

  Fallback --> Attempt

  Attempt --> Failed: terminal or routes exhausted

  Success --> [*]

  Failed --> [*]

```

After first visible stream event:

```text

RetrySame/Fallback disabled

```

unless protocol explicitly exposes restart.

---

## Router tests

Test:

```text

restricted data never routes public

tool request never routes non-tool model

strict schema requires compatible deployment

budget downgrade only to eval-approved route

conversation stickiness

provider cooldown

region requirement

no route error

```

---

## Contract tests

Each provider adapter:

```text

canonical request

→ native request snapshot

native fixture response

→ canonical response

stream event sequence

errors

usage

tool calls

structured output

cancellation

```

Provider SDK upgrade requires these tests.

---

## Evals

Gateway route change must run workflow evals.

Dimensions:

```text

quality

schema adherence

tool selection

language

safety

latency

tokens

cost

```

Fallback route needs its own acceptance threshold.

---

## Shadow traffic

Send copy to candidate route:

```text

do not return response

do not execute tools

redact according to policy

respect provider data policy

budget shadow traffic

```

Compare:

```text

quality

tokens

latency

schema

tool proposal

```

Never shadow irreversible tool execution.

---

## Canary

Stable assignment:

```text

workflow + conversation/tenant hash

```

Monitor:

```text

error

latency

fallback

cost

quality feedback

schema

```

Automatic rollback thresholds.

---

## Prompt compatibility

Gateway may not own prompts, but route registry can declare:

```text

approved prompt families

```

Example:

```text

support-v12 evaluated on support-balanced

```

If client sends unknown prompt version to restricted route, gateway can reject or mark unverified.

---

## Provider lifecycle

Models can be:

```text

preview

stable

deprecated

retiring

disabled

```

Registry tracks:

```text

deprecation date

replacement

migration owner

eval status

```

Do not let provider alias update silently change production behavior.

---

## Capacity planning

Inputs:

```text

request rate

input/output token distribution

concurrency

TTFT

stream duration

agent calls per task

provider RPM/TPM

gateway CPU/network

```

Token throughput often matters more than raw request count.

---

### Little’s Law intuition

```text

concurrency ≈ throughput × average duration

```

Long streaming calls increase concurrent connections even at moderate RPS.

---

## Kubernetes deployment

Components:

```text

gateway data plane Deployment

control/config service

Redis

PostgreSQL

OpenTelemetry Collector

secret manager integration

```

---

### Autoscaling

Signals:

```text

CPU

active requests

active streams

queue depth

event-loop lag

```

CPU alone may under-represent I/O-bound saturation.

---

### Graceful shutdown

On Pod termination:

- stop admission;

- mark draining;

- finish or cancel streams;

- release reservations;

- flush usage/audit;

- close provider clients;

- honor termination grace period.

---

### Pod disruption

Long streams complicate rollout.

Use:

- readiness false before shutdown;

- sufficient grace period;

- maxUnavailable;

- client reconnect strategy;

- no infinite streams.

---

## Security

### Threats

```text

stolen gateway key

provider credential exposure

tenant spoofing

cross-tenant cache

prompt/content logging

SSRF multimodal URL

tool schema leakage

admin config takeover

unapproved provider route

cost exhaustion

```

---

### Admin plane

Separate:

```text

public inference API

admin/config API

metrics

health

```

Admin API:

- private network;

- strong auth;

- RBAC;

- audit;

- no shared client keys;

- change approval.

---

### Request signing

For internal high-trust environments:

```text

mTLS/JWT preferred

```

API keys need:

- hash at rest;

- prefix;

- rotation;

- scopes;

- expiry;

- rate limits;

- last-used audit.

---

### Prompt confidentiality

Gateway operators potentially can observe prompts.

Controls:

- minimal access;

- no content logs;

- encryption;

- private networking;

- separate restricted gateway;

- confidential compute/private model if required.

A gateway is a concentration of sensitive traffic and credentials.

---

## Failure modes

### Lowest common denominator

All provider features removed to preserve abstraction.

Result: gateway is easy but uncompetitive.

### Fake portability

Same API field translated with different semantics without warning.

### Retry storm

Application + gateway + SDK all retry.

### Semantic fallback

Cheaper model chosen after primary refusal and violates intended behavior.

### Cross-tenant cache

Cache key missing tenant/policy.

### Budget race

Parallel requests exceed remaining budget.

### Streaming fallback after output

Client receives duplicated/inconsistent response.

### Provider alias drift

Actual model changes without eval.

### Logging enabled globally

Prompts and secrets leak.

### Rate limit only by request

One huge context consumes token quota.

### Region fallback ignores compliance

Request processed outside approved geography.

### One global circuit breaker

One bad model disables all provider routes.

---

## Production case

### Symptom

Support assistant intermittently returned malformed tool calls and doubled cost after provider fallback was enabled.

### Configuration

```text

primary:

  strict structured-output model



fallback:

  cheaper model with generic JSON mode

```

Gateway considered both compatible because:

```text

supports tools = true

supports JSON = true

```

Primary received 429 during peak.

Fallback:

- generated tool arguments with additional fields;

- selected tool more often;

- used longer outputs;

- application repair-retried;

- some calls reached tool executor after permissive deserialization.

### Observability

Technical availability improved:

```text

fewer failed requests

```

But:

```text

schema failures increased

repair calls increased

tool calls increased

cost per successful task increased

```

### Root causes

- capability model too coarse;

- fallback not evaluated for workflow;

- JSON mode treated as strict schema;

- permissive DTO parser;

- semantic repair hidden in gateway;

- success SLO measured only HTTP availability.

### Fix

1. Capability:

   ```text

   structured_output.mode = strict_schema

   ```

2. Remove incompatible fallback for tool workflow.

3. Same-model multi-region fallback first.

4. Strict parser rejects unknown fields.

5. Tool executor validates domain semantics.

6. Workflow eval for every route.

7. SLO includes schema-valid completion and cost per success.

8. Canary fallback policy.

9. Record actual route/model on each trace.

### Senior conclusion

High availability through semantically incompatible fallback is not reliability. Gateway route compatibility must be proven at workflow level.

---

## Что упускают на Middle, но обязаны знать на Senior

1. LLM Gateway is not merely API key proxy.

2. Logical model alias, deployment and actual snapshot are different entities.

3. OpenAI-compatible transport does not guarantee semantic portability.

4. Provider quotas and internal tenant quotas require separate accounting.

5. Budget admission needs reservation to avoid races.

6. Retry policies must account for SDK and application retries.

7. Fallback compatibility is an eval result, not a capability checkbox.

8. Streaming changes retry, fallback and idempotency semantics.

9. Tool/schema portability is one of the hardest adapter problems.

10. Prompt caching and response caching are different layers.

11. Data residency can conflict with global/cross-region availability routing.

12. Provider model aliases can drift and require actual-model telemetry.

13. Cost routing without quality feedback is dangerous.

14. Gateway audit and irreversible tool audit have different retention/sampling.

15. Gateway configuration is production code and needs versioned rollout.

---

## Типичные ошибки и антипаттерны

### 1. `model` passed directly to provider

No policy or migration control.

### 2. All providers behind one DTO

Provider-specific semantics silently lost.

### 3. Retry all errors

Wastes cost and repeats invalid requests.

### 4. Fallback to any available model

Quality/schema/tool failure.

### 5. Request-based rate limiting only

Ignores tokens and streams.

### 6. Cache without tenant

Data leak.

### 7. Raw prompt logging

Privacy incident.

### 8. Global breaker per provider

Unrelated models disabled.

### 9. Dynamic price hardcoded

Wrong chargeback.

### 10. Silent context truncation

Critical instruction lost.

### 11. Tools dropped on unsupported route

Model answers without required authoritative action.

### 12. Admin API on public gateway key

Config takeover.

---

## Практика руками

1. Define canonical request/response.

2. Create logical model registry.

3. Implement OpenAI adapter.

4. Implement second provider adapter.

5. Add capability matrix.

6. Add strict unsupported-capability error.

7. Add workload authentication.

8. Map identity to tenant/policy.

9. Add model allowlist.

10. Add request byte/token limits.

11. Implement local token bucket.

12. Move quota state to Redis.

13. Add reservation/reconciliation.

14. Implement pricing registry.

15. Calculate cost per request.

16. Add static routing.

17. Add weighted canary.

18. Add sticky conversation routing.

19. Add route health/cooldown.

20. Implement bounded retry.

21. Verify no double retry with SDK.

22. Add same-model fallback.

23. Add eval-gated alternate fallback.

24. Implement circuit breaker per deployment.

25. Add bulkhead for agents.

26. Add interactive/background queues.

27. Implement SSE event normalization.

28. Cancel upstream on disconnect.

29. Test slow client backpressure.

30. Normalize tool calls.

31. Add strict schema capability.

32. Add prompt caching metrics.

33. Build exact response cache.

34. Test cross-tenant cache isolation.

35. Add OTEL trace.

36. Add token/cost metrics.

37. Capture actual provider model.

38. Add audit config changes.

39. Add provider kill switch.

40. Add model/tenant kill switch.

41. Run shadow traffic without tools.

42. Canary a new route.

43. Simulate provider 429.

44. Simulate mid-stream failure.

45. Test graceful Kubernetes shutdown.

---

## Interview questions

1. What problem does an LLM Gateway solve?

2. OpenAI-compatible API: benefits and limitations?

3. How should model routing work?

4. How do you design provider fallbacks safely?

5. How do token quotas and monetary budgets work?

6. How do retries differ for streaming?

7. How do you normalize tool calls and structured output?

8. How do you protect data and provider credentials?

9. What telemetry should the gateway produce?

10. How do you deploy and roll out gateway configuration?

---

## 50 follow-up questions

1. What is a logical model alias?

2. Deployment vs model snapshot?

3. What belongs in control plane?

4. What belongs in data plane?

5. Library vs proxy vs sidecar gateway?

6. Why is OpenAI compatibility leaky?

7. When allow provider-native passthrough?

8. What belongs in capability registry?

9. How authenticate workloads?

10. How rotate provider credentials?

11. How map tenant securely?

12. What is model authorization?

13. How enforce data residency?

14. What is admission control?

15. How estimate tokens?

16. Why reserve output tokens?

17. RPM vs TPM?

18. Internal quota vs provider quota?

19. Why budget reservation is needed?

20. How reconcile actual usage?

21. What is weighted routing?

22. Why use sticky routing?

23. How route by capability?

24. How route by cost safely?

25. How detect route health?

26. Which errors are retryable?

27. How prevent nested retries?

28. What is a retry budget?

29. Same-model vs alternate-model fallback?

30. Why fallback requires evals?

31. Why no fallback after stream output?

32. Which timeouts are needed?

33. How circuit breaker should be scoped?

34. Why separate bulkheads?

35. How handle client cancellation?

36. How normalize streaming events?

37. JSON mode vs strict schema?

38. Who validates business semantics?

39. What gateway does with tool definitions?

40. Prompt cache vs response cache?

41. How design safe cache key?

42. When semantic cache is unsafe?

43. How handle embedding model fallback?

44. Which LLM metrics are required?

45. Why capture actual model?

46. How correlate quality with route?

47. How perform shadow traffic?

48. What are gateway kill switches?

49. How gracefully shut down streaming gateway?

50. How investigate semantic fallback incident?

---

## Шпаргалка на 30 секунд

- Gateway = centralized inference policy and traffic control.

- App uses logical model alias.

- Registry maps alias → eval-approved routes.

- OpenAI-compatible API is transport baseline, not semantic guarantee.

- Authenticate service, derive tenant server-side.

- Enforce model/data-region/tool policies.

- Rate-limit requests and tokens.

- Reserve budget before call, reconcile usage after.

- Retry only transient errors with deadline/budget.

- Same-model fallback first.

- Alternate fallback only after workflow eval.

- No invisible fallback after streaming starts.

- Strict schema ≠ JSON mode.

- Never silently drop unsupported tools/options.

- Cache key includes tenant, model, prompt, tools and policy.

- Raw prompt logging off by default.

- Record logical model, route, actual model, usage and cost.

- Config/version changes use canary and rollback.

- JD/business tool authorization remains outside generic model routing.

- Gateway availability without semantic compatibility is false reliability.

---

## Что почитать дальше

1. [OpenAI — Production best practices](https://developers.openai.com/api/docs/guides/production-best-practices) — rate limits, architecture and production operation.

2. [OpenAI — API deployment checklist](https://developers.openai.com/api/docs/guides/deployment-checklist) — latency, caching, cost and release considerations.

3. [OpenAI — Rate limits](https://developers.openai.com/api/docs/guides/rate-limits) — request/token limits and retry guidance.

4. [OpenAI — Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) — stable prefixes, caching behavior, cost and latency.

5. [OpenAI — Latency optimization](https://developers.openai.com/api/docs/guides/latency-optimization) — model, token, parallelization and streaming levers.

6. [OpenAI — Cost optimization](https://developers.openai.com/api/docs/guides/cost-optimization) — request, token, model and batch cost controls.

7. [Anthropic — Rate limits](https://docs.anthropic.com/en/api/rate-limits) — organization/workspace limits and token buckets.

8. [Anthropic — Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) — cache prefixes and throughput/cost behavior.

9. [Anthropic — Token counting](https://docs.anthropic.com/en/docs/build-with-claude/token-counting) — preflight token counting for routing and limits.

10. [AWS Bedrock — Inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html) — usage/cost tracking and cross-region routing.

11. [AWS Bedrock — Cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html) — throughput, geography and residency trade-offs.

12. [AWS Bedrock — Model invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html) — invocation metadata and optional content logging.

13. [Spring AI — Chat Client API](https://docs.spring.io/spring-ai/reference/api/chatclient.html) — Java provider-neutral chat client and streaming.

14. [Envoy AI Gateway](https://aigateway.envoyproxy.io/docs/) — Kubernetes-native AI traffic policy, routing and rate limiting.

15. [Envoy AI Gateway — MCP Gateway](https://aigateway.envoyproxy.io/docs/0.5/capabilities/mcp/) — MCP aggregation, auth, tool filtering and policy.

16. [LiteLLM — Routing and load balancing](https://docs.litellm.ai/docs/routing-load-balancing) — deployments, routing, fallbacks and health.

17. [LiteLLM — AI Gateway](https://docs.litellm.ai/docs/simple_proxy) — unified proxy, virtual keys, spend and budgets.

18. [OpenTelemetry — GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — model operation telemetry.

19. [OpenTelemetry — MCP semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/mcp/) — MCP client/server instrumentation.

---

## Недостающие смежные темы

- [[14_AI_Engineering/AI Engineering Master Map|AI Engineering Master Map]] — full AI production architecture.

- [[14_AI_Engineering/AI Observability|AI Observability]] — traces, tokens, cost and trajectory.

- [[14_AI_Engineering/AI Engineering Master Map|AI Security]] — data policy, injection and excessive agency.

- [[14_AI_Engineering/AI Engineering Master Map|AI Agents]] — bounded loops, tools and approvals.

- Model Context Protocol — MCP gateway and tool policy.

- [[14_AI_Engineering/AI Engineering Master Map|LLM Evals]] — route and fallback compatibility.

- [[14_AI_Engineering/AI Engineering Master Map|Prompt Engineering]] — prompt versioning and cache-friendly structure.

- [[14_AI_Engineering/AI Engineering Master Map|Context Engineering]] — context budgets and compaction.

- [[14_AI_Engineering/Spring AI|Spring AI]] — Java model adapters and observations.

- [[14_AI_Engineering/Spring AI|LangChain4j]] — provider integrations and AI Services.

- Resilience4j — retry, breaker, limiter and bulkhead.

- Redis — distributed quota, leases and cache.

- [[12_Observability_Production/OpenTelemetry|OpenTelemetry]] — gateway and provider spans.

- Kubernetes Gateway API — data-plane deployment and policy.

- API Gateway — auth, routing, limits and admin plane.

- [[12_Observability_Production/SLI SLO SLA|SLI SLO SLA]] — availability, semantic success and cost SLO.

- [[12_Observability_Production/Production Debugging Master Map|Production Debugging Master Map]] — provider, routing and streaming incidents.
