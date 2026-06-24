# Design Guardrails and Fallback for LLM Reliability

> Target: Anthropic FDE/SWE Interview — Staff/Senior Level

---

## Phase 1 — Problem Clarification & Scoping

### What the System Is

A production reliability layer that sits between client applications and LLM inference backends, enforcing safety guardrails (content filtering, rate limiting, prompt injection detection) and providing intelligent fallback mechanisms (model cascade, degraded-mode responses, circuit breaking) to meet latency and availability SLAs even when the primary model is slow, overloaded, or producing unsafe output.

---

### Functional Requirements

**In scope (top 5):**

1. **Input guardrail enforcement** — Inspect every incoming prompt for policy violations (harmful content, prompt injection, PII leakage) and block or sanitize before forwarding to the model.
2. **Output guardrail enforcement** — Inspect every streamed or complete model response for safety policy violations before delivering to the client.
3. **Fallback cascade** — When the primary model is unavailable, over budget, or breaching latency SLA, automatically route to a cheaper/smaller fallback model or a cached/static response.
4. **Circuit breaking** — Detect when an upstream model endpoint is degraded and open the circuit to stop fan-out failures; probe for recovery.
5. **Observability and audit trail** — Log every guardrail decision (allow/block/sanitize) with the original prompt hash, policy version, and outcome for compliance and model improvement.

**Explicitly out of scope:**
- Model training or fine-tuning pipelines
- Prompt template management / versioning UI
- Multi-turn conversation state storage (handled by calling application)
- Billing and quota management (separate billing service)
- A/B routing for model experiments (handled by separate experimentation layer)

---

### Non-Functional Requirements

| Axis | Requirement | Concrete Target |
|---|---|---|
| Scale | Concurrent requests across all tenants | 50,000 RPS peak; 10,000 RPS sustained |
| Latency (guardrail overhead) | P99 added latency from guardrail layer | < 50ms for input check; < 30ms for output check |
| Latency (TTFT) | Time-to-first-token including guardrail | < 500ms P99 for streaming responses |
| Availability | Guardrail service uptime | 99.99% (< 52 min/year downtime) |
| Consistency | Guardrail policy enforcement | Strong — all requests use the same policy version within a deployment window |
| Durability | Audit log retention | Zero loss; 90-day hot, 7-year cold storage |
| Read/Write ratio | Audit reads vs writes | 1:20 (mostly writes during inference, rare reads for compliance audits) |
| Fallback SLA | P99 fallback completion time | < 2,000ms for full response; streaming fallback starts within 200ms |

---

### Capacity Estimation

**Assumptions:**
- 50K RPS peak, average prompt = 500 tokens, average response = 300 tokens
- Guardrail classifier: ~200 bytes of signal metadata per request
- Audit log entry: ~2KB (prompt hash + metadata + policy decision + model output hash)

**Storage:**
- Audit logs: 50,000 req/s × 2KB × 86,400 s/day = ~8.6 TB/day hot writes
- Policy store: < 100MB (small; rules and embeddings for classifiers)
- Circuit breaker state: < 1MB in Redis (counters per endpoint)
- Prompt/response cache (for fallback): 10M cached entries × 4KB avg = ~40GB

**Bandwidth:**
- Inbound (prompts): 50,000 RPS × 500 tokens × 4 bytes/token = ~100 GB/s token throughput to model
- Outbound (responses): 50,000 RPS × 300 tokens × 4 bytes = ~60 GB/s
- Guardrail side-channel traffic: 50,000 RPS × 200 bytes = ~10 MB/s (negligible)

**Compute:**
- Guardrail classifiers: lightweight distilled models (~125M params); 1 GPU can handle ~5K RPS; need 10 GPU replicas at peak
- Circuit breaker / fallback orchestrator: CPU-bound; 20 stateless pods at 2,500 RPS each

---

## Phase 2 — Core Entities & Data Model

| Entity | Key Fields | Storage | Rationale |
|--------|-----------|---------|-----------|
| `GuardrailPolicy` | `policy_id`, `version`, `rules[]`, `published_at`, `retired_at` | PostgreSQL | Infrequent writes with strong consistency; cached in Redis after load |
| `RequestContext` | `request_id`, `tenant_id`, `prompt_hash`, `model_target`, `timestamp`, `guardrail_input_result` | Cassandra | Append-only audit trail at 50K RPS; partitioned by `(tenant_id, date)` for time-range queries |
| `GuardrailDecision` | `decision_id`, `request_id`, `phase`, `classifier_scores`, `action`, `latency_ms`, `policy_version` | Cassandra | Co-located with `RequestContext` on same partition key for locality and full audit trail joins |
| `CircuitBreakerState` | `endpoint_id`, `state`, `failure_count`, `error_rate_1m`, `last_state_change`, `next_probe_at` | Redis | Sub-ms read/write required on every request path; ephemeral and rebuilt from metrics on failure |
| `FallbackCacheEntry` | `cache_key`, `response_text`, `model_used`, `quality_score`, `hit_count`, `created_at` | Redis (hot) + S3 (cold) | Semantic cache needs LRU eviction in Redis; S3 provides durability for high-quality entries |
| `ModelEndpoint` | `endpoint_id`, `model_family`, `priority_tier`, `cost_per_token`, `health_status`, `avg_latency_p99_ms` | PostgreSQL | Low cardinality (< 100 rows); config data requiring strong consistency |
| `AuditLog` | `log_id`, `request_id`, `tenant_id`, `event_type`, `payload_hash`, `outcome`, `timestamp` | Kafka → S3 (via Flink) | Write-once append log; compliance requires immutability and long retention with zero hot-path blocking |

`RequestContext` and `GuardrailDecision` share the same Cassandra partition key so a full per-request audit trail (context + both guardrail phases) can be read in a single partition scan without cross-node joins. `CircuitBreakerState` is intentionally ephemeral — if Redis fails, the Router falls back to PostgreSQL for policy reads and reconstructs CB counters from in-memory state, preventing a Redis outage from cascading into a routing failure. `FallbackCacheEntry` uses a semantic (vector-similarity) key rather than an exact hash, so the `quality_score` field — populated by an LLM judge or human preference signal — gates whether a cached response is safe to serve to a new but similar prompt.

---

## Phase 3 — API Design

### Summary

| # | Method | Path | Purpose | Auth |
|---|--------|------|---------|------|
| 1 | `POST` | `/v1/inference` | Submit inference request with guardrail enforcement and fallback | API key |
| 2 | `POST` | `/v1/guardrail/check` | Standalone guardrail pre-flight check on arbitrary text | API key |
| 3 | `GET` | `/v1/circuit-breakers` | Get current circuit breaker state for all model endpoints | Operator |
| 4 | `PUT` | `/v1/guardrail/policies/:policy_id/publish` | Publish a new guardrail policy version with rollout strategy | Admin |
| 5 | `GET` | `/v1/audit/requests/:request_id` | Retrieve full audit trail for a specific request | Compliance |

---

**`POST /v1/inference`** — _Submit an inference request; enforces input/output guardrails and triggers fallback cascade as needed_

Request:
```json
{
  "model": "claude-opus-4",
  "messages": [{ "role": "user", "content": "..." }],
  "max_tokens": 1024,
  "stream": true,
  "guardrail_profile": "strict",
  "fallback_policy": {
    "enabled": true,
    "max_fallback_tier": 2,
    "latency_sla_ms": 1500
  }
}
```

Response `200` (stream=true — SSE events):
```json
{ "type": "content_block_delta", "delta": { "text": "..." } }
{ "type": "guardrail_event", "phase": "output", "action": "allow" }
{ "type": "message_stop", "fallback_used": false, "model_used": "claude-opus-4" }
```

Response `200` (stream=false):
```json
{
  "id": "req_...",
  "content": "...",
  "model_used": "claude-opus-4",
  "guardrail_result": { "input": "allow", "output": "allow" },
  "fallback_used": false,
  "usage": { "input_tokens": 512, "output_tokens": 243 }
}
```

Error cases: `400` (input blocked by guardrail), `401` (invalid API key), `429` (rate limit exceeded), `503` (all model tiers unavailable)

---

**`POST /v1/guardrail/check`** — _Standalone guardrail check for pre-flight validation of arbitrary text_

Request:
```json
{
  "text": "...",
  "phase": "input",
  "policy_version": "2.4.1"
}
```

Response `200`:
```json
{
  "decision": "sanitize",
  "violations": [{ "rule_id": "harm-001", "score": 0.87, "category": "violence" }],
  "sanitized_text": "...",
  "latency_ms": 18,
  "policy_version": "2.4.1"
}
```

Error cases: `400` (missing or invalid `phase`), `401` (unauthorized), `404` (policy version not found)

---

**`GET /v1/circuit-breakers`** — _Get current circuit breaker state for all registered model endpoints_

Response `200`:
```json
{
  "endpoints": [
    {
      "endpoint_id": "claude-opus-4-us-east-1",
      "state": "closed",
      "error_rate_1m": 0.002,
      "p99_latency_ms": 380
    },
    {
      "endpoint_id": "claude-haiku-4-us-east-1",
      "state": "open",
      "error_rate_1m": 0.34,
      "next_probe_at": "2026-06-24T14:22:00Z"
    }
  ]
}
```

Error cases: `401` (unauthorized), `403` (insufficient scope — requires operator-level)

---

**`PUT /v1/guardrail/policies/:policy_id/publish`** — _Publish a new guardrail policy version with an optional canary or shadow rollout strategy_

Request:
```json
{
  "version": "2.5.0",
  "rules": [
    { "rule_id": "harm-001", "type": "content", "threshold": 0.75, "action": "block" },
    { "rule_id": "inject-001", "type": "injection", "threshold": 0.60, "action": "sanitize" }
  ],
  "rollout_strategy": "canary",
  "canary_percentage": 5
}
```

Response `200`:
```json
{
  "policy_id": "...",
  "version": "2.5.0",
  "state": "canary_rollout",
  "canary_percentage": 5
}
```

Error cases: `400` (invalid rule schema), `401` (unauthorized), `403` (requires admin scope), `409` (version already published)

---

**`GET /v1/audit/requests/:request_id`** — _Retrieve the full guardrail and routing audit trail for a specific request_

Response `200`:
```json
{
  "request_id": "...",
  "tenant_id": "...",
  "timestamp": "2026-06-24T14:00:00Z",
  "input_guardrail": { "action": "allow", "latency_ms": 22, "policy_version": "2.4.1" },
  "output_guardrail": { "action": "sanitize", "violations": ["..."], "latency_ms": 19 },
  "routing": { "primary_model": "claude-opus-4", "fallback_used": false },
  "model_used": "claude-opus-4"
}
```

Error cases: `401` (unauthorized), `403` (requires compliance/operator scope), `404` (request ID not found)

---

## Phase 4 — High-Level Architecture

```mermaid
graph LR
    Client(["Client\n(API Consumer)"])
    GW["API Gateway\n(Auth · Rate Limit · TLS)"]

    subgraph GuardrailLayer["Guardrail & Routing Layer"]
        InputGuard["Input Guardrail\nService"]
        Router["Inference Router\n(Fallback Orchestrator)"]
        OutputGuard["Output Guardrail\nService"]
    end

    subgraph ModelTier["Model Endpoints"]
        Primary["Primary Model\n(claude-opus-4)"]
        FallbackFast["Fallback Fast\n(claude-sonnet-4)"]
        FallbackSmall["Fallback Small\n(claude-haiku-4)"]
        StaticResp["Static Response\nStore (S3)"]
    end

    subgraph StateStores["State & Data"]
        Redis[("Redis\n(CB State · Policy Cache\n· Semantic Cache)")]
        Cassandra[("Cassandra\n(Audit Trail)")]
        PolicyDB[("PostgreSQL\n(Policies · Endpoints)")]
    end

    Queue[["Kafka\n(Audit Events · Metrics)"]]
    Workers["Flink Workers\n(Audit Sink · Metrics Agg)"]
    S3Cold[("S3\n(Cold Audit · Cache)")]

    Client -->|"HTTPS / SSE"| GW
    GW -->|"forward + auth context"| InputGuard
    InputGuard -->|"allow / block / sanitize"| Router
    InputGuard -->|"policy read"| Redis
    Router -->|"CB state read/write"| Redis
    Router -->|"semantic cache lookup"| Redis
    Router -->|"primary attempt"| Primary
    Router -->|"tier-1 fallback"| FallbackFast
    Router -->|"tier-2 fallback"| FallbackSmall
    Router -->|"tier-3 static"| StaticResp
    Primary -->|"token stream"| OutputGuard
    FallbackFast -->|"token stream"| OutputGuard
    FallbackSmall -->|"token stream"| OutputGuard
    OutputGuard -->|"filtered stream"| Client
    OutputGuard -->|"policy read"| Redis
    InputGuard -->|"audit event"| Queue
    OutputGuard -->|"audit event"| Queue
    Router -->|"routing event"| Queue
    Queue -->|"consume"| Workers
    Workers -->|"write"| Cassandra
    Workers -->|"cold archive"| S3Cold
    PolicyDB -->|"policy load on startup"| Redis
```

### Component Roles

| Component | Role |
|---|---|
| **API Gateway** | TLS termination, API key authentication, per-tenant rate limiting, request ID injection. Stateless; horizontally scaled. |
| **Input Guardrail Service** | Runs distilled classifier models (harm detection, prompt injection, PII) against the incoming prompt. Returns allow/block/sanitize decision in < 50ms P99. Reads active policy from Redis. |
| **Inference Router** | The brain of fallback orchestration. Checks circuit breaker state, semantic cache, and SLA budget. Selects which model tier to call. Implements retry with jitter and timeout budgets. |
| **Output Guardrail Service** | Inspects model output tokens (streaming or batch) for safety violations. Operates on a sliding window buffer for streaming; terminates stream early on block. |
| **Primary / Fallback Models** | Tiered model endpoints: claude-opus-4 (primary), claude-sonnet-4 (fast fallback), claude-haiku-4 (small fallback), static S3 responses (last resort). |
| **Redis** | Three duties: circuit breaker counters (ephemeral, TTL-based), guardrail policy cache (loaded from Postgres on deploy), semantic response cache (LRU, ~40GB). |
| **Cassandra** | Append-only audit trail at 50K RPS write throughput. Partitioned by `(tenant_id, date)` for time-range audit queries. |
| **PostgreSQL** | Source of truth for policies and endpoint configuration. Low write frequency, strong consistency. |
| **Kafka** | Decouples hot path (guardrail + routing) from audit writes and metrics aggregation. Provides durability for downstream consumers. |
| **Flink Workers** | Consume Kafka audit events, write to Cassandra, aggregate metrics (error rates, latency percentiles per endpoint), and feed circuit breaker state updates back to Redis. |

### End-to-End Flows

**FR1 — Input guardrail enforcement:**
Client POST → API Gateway (auth + rate limit) → Input Guardrail Service (reads policy from Redis, runs classifier, returns decision in < 50ms) → if block: 400 response + audit event; if sanitize: modified prompt forwarded; if allow: forwarded to Router.

**FR2 — Output guardrail enforcement:**
Model token stream → Output Guardrail Service (sliding window classifier, buffers N tokens before release to client) → if violation detected: stream terminates with `guardrail_stop` event + audit log; otherwise tokens forwarded to client via SSE.

**FR3 — Fallback cascade:**
Router checks CB state in Redis for primary endpoint → if open or latency SLA exceeded mid-request → Router cancels primary attempt, picks next tier (sonnet → haiku → static) → re-issues request to fallback → streams result through Output Guardrail.

**FR4 — Circuit breaking:**
Flink continuously aggregates error rates per endpoint from Kafka events. When error_rate_1m > 0.15 threshold: Flink writes `state=open` to Redis. Router reads this on each request. After TTL (30s), state transitions to `half-open`; next successful probe closes it.

**FR5 — Audit trail:**
Every guardrail decision and routing event is published to Kafka (fire-and-forget, < 1ms overhead). Flink workers consume and write to Cassandra with exactly-once semantics via Flink's checkpointing.

---

## Phase 5 — Deep Dives

### Deep Dive 1: Streaming Output Guardrails Without Breaking TTFT

**Problem:** Output guardrails need to inspect content for safety, but streaming is the primary delivery mode. You cannot buffer the entire response before releasing it — that destroys TTFT and UX. However, releasing tokens as soon as they arrive means a violation detected at token 800 has already been sent to the client.

**Naive solution:** Buffer the entire response, run classifier, then stream or block.
- Drawback: TTFT becomes equivalent to total generation time (~2–10 seconds). Unacceptable for interactive use cases.

**Good solution:** Fixed sliding window buffer (e.g., buffer 50 tokens, release oldest 25 when buffer is full). Run classifier on each window.
- Drawback: Window size is a blunt instrument. Violations that span a sentence boundary may be split across windows. False negative risk. Also adds 50-token latency (~100ms at typical speed).

**Great solution:** Speculative streaming with async classifier and early termination.

Three concurrent threads per request:
1. **Token relay thread**: Buffers an initial "safe head" (first 20 tokens) then begins forwarding tokens to client with a short rolling buffer (20 tokens behind live position).
2. **Async classifier thread**: Continuously feeds token batches (every 30 tokens) to the guardrail classifier. Classifier runs on GPU-batched inference with ~15ms latency per batch.
3. **Termination controller**: If classifier returns a violation at any batch, sends `guardrail_stop` SSE event to client, closes the stream, and logs the event. The 20-token buffer lag means the client sees tokens up to the violation boundary but not the violation itself.

For the hardest category (delayed-reveal jailbreaks that complete a harmful sentence only at token 300+): the classifier uses a sliding context window that always includes the full prior 256 tokens of context to detect multi-turn semantic violations.

**Trade-off:** 20-token (roughly 15ms) latency added to the live stream vs zero false deliveries of policy-violating content. Acceptable for production.

```mermaid
sequenceDiagram
    actor Client
    participant OG as Output Guardrail
    participant CB as Classifier (GPU)
    participant Model as Primary Model

    Client->>OG: SSE connection open (inference in flight)
    Model-->>OG: token stream begins

    loop Every 30 tokens received
        OG->>CB: classify(token_batch, context_window)
        CB-->>OG: {score: 0.12, action: "allow"}
        OG-->>Client: release buffered tokens (20-token lag)
    end

    Model-->>OG: token batch N (contains violation)
    OG->>CB: classify(token_batch_N, context_window)
    CB-->>OG: {score: 0.91, action: "block"}

    alt violation detected
        OG-->>Client: data: {"type": "guardrail_stop", "reason": "policy_violation"}
        OG->>OG: close stream, discard buffer
        OG->>OG: publish audit event to Kafka
    else no violation
        OG-->>Client: release buffered tokens
        Model-->>OG: [message_stop]
        OG-->>Client: data: {"type": "message_stop", "guardrail": "pass"}
    end
```

---

### Deep Dive 2: Intelligent Fallback Cascade with Latency Budget Tracking

**Problem:** Fallback is not binary. A request arrives with a 1500ms SLA. The primary model starts streaming but at token 100 the P99 latency looks like it will exceed the budget. Do you abandon the in-flight request and retry on a faster model, incurring double the cost? Or do you wait? And what if the faster model is also degraded?

**Naive solution:** Hard timeout — if primary doesn't respond in X ms, cancel and retry on fallback model from scratch.
- Drawback: Double spend on tokens (pay for partial primary generation that gets discarded). Cold retry adds another model round-trip. For streaming, the client sees a jarring gap.

**Good solution:** Speculative hedging — after a timeout threshold (e.g., 300ms without first token), simultaneously issue the same request to the fallback model while keeping the primary alive. First one to produce a first token "wins"; the loser is cancelled.
- Drawback: 2x model cost on hedged requests. For a 10% timeout rate, this adds 10% to GPU spend. Also, hedging doesn't help if fallback model itself is degraded.

**Great solution:** Budget-aware tiered routing with circuit breaker gating and semantic cache short-circuit.

The Inference Router maintains a per-request latency budget ledger:

```
budget_remaining = client_sla_ms - time_elapsed - estimated_completion_ms
```

On each routing decision:
1. **Semantic cache check** (< 5ms): Compute embedding of prompt, lookup nearest neighbor in Redis vector index. If cosine similarity > 0.97 and cache entry quality_score > 0.8, return cached response immediately. Zero model cost.
2. **Circuit breaker gate**: Check Redis for each endpoint's current CB state. Only consider `closed` or `half-open` (one probe) endpoints.
3. **Tier selection**: Pick highest-priority tier whose `p99_latency_estimate < budget_remaining * 0.7` (70% of budget to leave margin for output guardrail + network).
4. **Hedge trigger**: If TTFT exceeds `budget * 0.3` with no token received, asynchronously issue to next tier. Whichever responds first wins; loser is cancelled via HTTP/2 RST_STREAM.
5. **Fallback to static**: If all model tiers are in CB `open` state, serve a static fallback response from S3 with a `degraded_mode: true` flag in the response headers.

The circuit breaker state machine for each endpoint:

```mermaid
stateDiagram-v2
    [*] --> Closed: endpoint healthy at startup

    Closed --> Open: error_rate_1m > 15%\nOR p99_latency > 3× baseline\n(Flink writes state to Redis)

    Open --> HalfOpen: probe_timer expires\n(default: 30s)\nRouter sends 1 probe request

    HalfOpen --> Closed: probe succeeds\n(< 2× baseline latency)
    HalfOpen --> Open: probe fails\n(backoff doubles: 30s→60s→120s)

    Closed --> Closed: normal traffic\n(counters reset every 60s)
    Open --> Open: all requests\nrouted to fallback tier
```

**Trade-off:** Semantic cache trades response freshness for latency and cost. The quality_score gating (human-preference or LLM-judge rated) ensures only high-quality responses enter the cache. TTL of 24h prevents stale responses for time-sensitive queries.

---

### Deep Dive 3: Guardrail Policy Hot-Reload Without Request Disruption

**Problem:** Guardrail policies must be updatable in production (new attack vectors, refined thresholds) without requiring a service restart or introducing a window where different pods enforce different policy versions — which would make audit trails inconsistent and could allow brief policy bypass during rollouts.

**Naive solution:** Redeploy all guardrail pods with the new policy baked into the container image.
- Drawback: 5–10 minute rolling deploy window. During rollout, ~50% of requests use old policy and ~50% use new policy. Non-deterministic audit trails.

**Good solution:** Store policy in PostgreSQL, load into memory at pod startup, refresh every 60 seconds.
- Drawback: 60-second inconsistency window between policy publish and full enforcement. For a zero-day attack vector, 60 seconds of exposure is unacceptable. Also, Redis cache layer means pods may hold stale copies beyond the refresh interval.

**Great solution:** Versioned policy with pub/sub invalidation and canary rollout.

Policy update flow:
1. Operator publishes new policy version via `PUT /v1/guardrail/policies/:id/publish` with `rollout_strategy: "canary"`.
2. API writes new policy to PostgreSQL with state `canary`, percentage=5%.
3. API publishes `policy_updated` event to a Redis Pub/Sub channel (`guardrail:policy:updates`).
4. All Input/Output Guardrail pods are subscribed to this channel. On receiving the event, they atomically fetch the new policy from PostgreSQL and load it into an in-process cache keyed by `(policy_id, version)`.
5. The Router tags 5% of incoming requests with `use_policy_version: 2.5.0-canary` header.
6. Guardrail pods check the request tag: canary requests use version 2.5.0, all others use 2.4.1.
7. Flink monitors false-positive block rates and latency for canary vs stable. If canary metrics diverge, auto-rollback writes `state=retired` to the policy, re-publishing `stable` version to Pub/Sub.
8. After 30 minutes of clean canary metrics, auto-promote to 100%.

This gives strong consistency (all pods reload within 200ms of pub/sub event), safe canary testing, and instant rollback. The audit trail records `policy_version` on every decision, enabling post-hoc analysis of policy effectiveness.

---

## Phase 6 — Operational Maturity

### Observability

**Metrics (Prometheus + Grafana):**
- `guardrail_decision_total{phase, action, policy_version}` — rate of allow/block/sanitize decisions
- `guardrail_latency_ms{phase, percentile}` — P50/P95/P99 latency for input and output checks
- `inference_router_fallback_total{from_tier, to_tier, reason}` — fallback frequency and cause
- `circuit_breaker_state{endpoint_id, state}` — CB state changes (gauge)
- `semantic_cache_hit_rate` — cache effectiveness; target > 15% for cost savings
- `ttft_ms{model, tier}` — time-to-first-token broken down by model and fallback tier
- `output_guardrail_stream_terminations_total` — how often live streams are cut; leading indicator of attack patterns

**Logging:**
- Structured JSON logs with `request_id`, `tenant_id`, `policy_version`, `action`, `classifier_scores`, `latency_ms`
- Never log raw prompt or response content in application logs (only hashes + metadata for privacy)
- Correlation IDs propagated through all services via `X-Request-Id` header

**Tracing:**
- OpenTelemetry spans covering: API Gateway → Input Guardrail → Router (including CB check, cache lookup) → Model call → Output Guardrail → response delivery
- Span attributes include `model_tier`, `fallback_used`, `cache_hit`, `guardrail_action`
- Sampling: 100% for blocked/sanitized requests, 1% for allow

**Alerting (SLO-based):**
- Alert if guardrail P99 latency > 60ms for > 2 minutes (SLO budget burn)
- Alert if circuit breaker opens on primary model (PagerDuty)
- Alert if fallback rate > 5% sustained over 5 minutes (indicates systemic primary degradation)
- Alert if block rate spikes > 3σ above baseline (potential coordinated attack)

---

### Failure Modes & Mitigations

| Failure Mode | Detection | Mitigation |
|---|---|---|
| Guardrail classifier pod crash | Health checks fail, liveness probe | Kubernetes auto-restart; pre-warm spare replica; CB skips check with `degraded_guardrail` flag (log) |
| Redis unavailable | CB state reads fail; cache miss | Fall back to PostgreSQL for policy reads (slower but authoritative); disable semantic cache; CB state reconstructed from in-memory counters |
| All model tiers degraded simultaneously | CB open on all endpoints | Serve static fallback responses from S3 with `degraded_mode: true`; SRE alert; never return 500 to client |
| Policy classifier false positives spike | Block rate > 3σ above baseline | Auto-rollback policy canary; alert on-call; rate limit new policy rollouts to off-peak |
| Kafka lag grows (audit sink falls behind) | Consumer lag > 100K messages | Scale Flink workers; Kafka topic partitions pre-sized for 10× headroom; audit writes are non-blocking to hot path |
| Prompt injection bypasses classifier | Output guardrail catches downstream harm | Defense-in-depth: both input and output guardrails run independently; post-hoc analysis of classifier misses triggers model retraining |
| Thundering herd on fallback after CB opens | Sudden traffic spike to haiku tier | Fallback tiers have independent rate limits; Router adds jitter (0–100ms) to fallback retry timing; backpressure via semaphore on concurrent fallback requests |

---

### Deployment Strategy

**Blue-green deployment for guardrail service:**
- New guardrail pod version deployed alongside existing (blue=old, green=new)
- Traffic shifted 0% → 5% → 20% → 100% over 20 minutes via weighted routing in API Gateway
- Rollback: flip weight back to blue in < 30 seconds

**Policy rollout (independent of code deploy):**
- Canary policy rollout as described in Deep Dive 3
- Policies and code are versioned independently; a code deploy does not force a policy version bump

**DB migrations:**
- Expand-contract pattern for PostgreSQL schema changes
- Cassandra schema changes (add column only) are backward compatible; no migration locks

**Feature flags:**
- Semantic cache: can be disabled per-tenant without deploy
- Hedging strategy: configurable timeout thresholds via feature flag
- Classifier model version: swappable via config (A/B test new classifier without code change)

---

### Cost Reasoning

**Top 2 cost drivers:**

1. **GPU compute for guardrail classifiers** (~40% of total cost)
   - Classifier inference runs on GPU at ~5K RPS per GPU
   - Optimization: Use quantized INT8 classifiers (4× throughput, < 1% accuracy drop vs FP32)
   - Batch input checks: accumulate requests in 5ms windows, process as a batch → 3× GPU utilization improvement
   - Result: Same throughput at ~30% of the GPU spend

2. **Primary model token cost** (~50% of total cost, dominated by claude-opus-4 at peak)
   - Optimization A: Semantic cache hit rate of 15–20% eliminates 1 in 6 model calls entirely
   - Optimization B: Prompt caching via KV-cache reuse for system prompts and shared context prefixes (Anthropic's prompt caching API can reduce input token cost by 90% for cached prefixes)
   - Optimization C: Intelligent tier selection — for requests where the classifier detects low complexity, route to haiku-4 rather than opus-4 (2× cheaper per token, negligible quality delta for simple queries)
   - Combined, these optimizations target 35–45% reduction in model spend

---

## Key Insights

- **Defense-in-depth beats single-layer guardrails**: Running independent input and output guardrail checks means a prompt injection that slips through input inspection can still be caught when the model's harmful output is inspected — neither layer needs to be perfect in isolation.

- **Streaming and safety are fundamentally in tension**: The 20-token buffer lag approach (async classifier + rolling release) is the right trade-off — it preserves TTFT UX while bounding the maximum "leaked" content before a violation is caught. The buffer size is a tunable knob between latency and safety margin.

- **Semantic caching is the highest-leverage cost optimization**: A 15% cache hit rate on a 50K RPS system eliminates 7,500 model calls per second. At $0.015/1K output tokens and 300 tokens average, that is over $3,000 saved per hour at peak — dwarfing the cost of the Redis cluster by orders of magnitude.

- **Circuit breakers must live in shared state (Redis), not in-process**: Per-pod in-memory circuit breakers lead to split-brain where some pods route to a degraded primary while others have already failed over. Redis as the shared CB state store ensures all pods make the same routing decision within milliseconds of a threshold crossing.

- **Policy rollout is a distributed systems problem**: Hot-reloading guardrail policy via Redis Pub/Sub (< 200ms propagation to all pods) with canary percentage routing and automatic rollback on false-positive spikes is the production-grade answer — it eliminates the inconsistency window of polling while providing the safety of gradual rollout.
