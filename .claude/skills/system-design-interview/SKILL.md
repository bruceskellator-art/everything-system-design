# System Design Interview Skill

## Trigger

Invoked when the user asks for a system design answer, types `/system-design <question>`, or provides a system design question directly. Also use proactively when the user asks "how would you design X".

## Goal

Generate a comprehensive, interview-ready system design answer that follows the proven framework from top FAANG/AI-company interviews. The output should be detailed enough to study from and concise enough to fit a 45-minute interview. Tailor depth based on the question's target company when known.

---

## Output Format

Produce the answer as a structured markdown document with the following sections in order. Do not skip sections — adapt them to the question instead.

---

## Framework: 6-Phase Structure

### Phase 1 — Problem Clarification & Scoping (5–10 min)

**State what the system IS** in 1–2 sentences before requirements.

**Functional Requirements (pick top 3–5, explicitly de-scope the rest):**
- List the core user-facing operations the system must support
- Use verb-object format: "Users can upload photos", "System delivers messages in real-time"
- De-scope explicitly: "Out of scope: recommendations, analytics, admin dashboards"

**Non-Functional Requirements:**
Always cover these axes and assign concrete numbers:
| Axis | Question to answer | Typical answer |
|---|---|---|
| Scale | DAU, QPS reads, QPS writes | e.g. 10M DAU, 50K RPS reads |
| Latency | P99 acceptable latency | e.g. <200ms search, <100ms feed |
| Availability | Nines required | e.g. 99.99% for payments |
| Consistency | Strong vs eventual | e.g. eventual OK for feed, strong for bookings |
| Durability | Can we lose data? | e.g. 0 data loss for messages |
| Read/Write ratio | Skew direction | e.g. 100:1 read-heavy |

**Capacity Estimation (back-of-envelope):**
- Storage: (records/day) × (bytes/record) × (retention days)
- Bandwidth: (RPS) × (payload size)
- Compute: scale from QPS + SLA

---

### Phase 2 — Core Entities & Data Model (5 min)

List 4–7 core entities in a **table**, one row per entity. Keep field lists concise — 3–6 key fields only, no exhaustive schemas. The Rationale column is mandatory: one sentence on why this storage engine fits.

| Entity | Key Fields | Storage | Rationale |
|--------|-----------|---------|-----------|
| `<Name>` | `id`, `field1`, `field2`, `created_at` | PostgreSQL | Strong consistency needed; low write volume |
| `<Name>` | `id`, `user_id`, `payload`, `ts` | Cassandra | Append-only, time-ordered, 50K+ RPS writes |
| `<Name>` | `key` → `value`, `ttl` | Redis | Sub-ms lookup; ephemeral — rebuilt on failure |
| `<Name>` | `blob_key`, `size_bytes`, `content_type` | S3 | Binary blobs; CDN-served; object store fits naturally |

Add a brief paragraph after the table for any non-obvious cross-entity relationships or access patterns that drive the storage choices (e.g. "RequestContext and GuardrailDecision share a Cassandra partition key so audit joins are local reads").

**Storage selection heuristics:**
- Relational (PostgreSQL): strong consistency, complex joins, transactions (bookings, payments, user accounts)
- Document (MongoDB/DynamoDB): flexible schema, nested data, moderate scale (user profiles, catalogs)
- Wide-column (Cassandra/HBase): massive write throughput, time-series, high availability (messages, activity logs, metrics)
- Key-Value (Redis/DynamoDB): sub-ms lookups, caching, leaderboards, sessions
- Object Store (S3/GCS): blobs, media, large files
- Search (Elasticsearch): full-text, faceted search, fuzzy match
- Graph (Neo4j): relationship traversal, social graphs, recommendations
- Time-series (InfluxDB/TimescaleDB): metrics, IoT, financial ticks

---

### Phase 3 — API Design (5 min)

Start with a **summary table** — one row per endpoint, scannable at a glance:

| # | Method | Path | Purpose | Auth |
|---|--------|------|---------|------|
| 1 | `POST` | `/v1/<resource>` | Create … | API key |
| 2 | `GET` | `/v1/<resource>/:id` | Fetch … | Bearer JWT |
| 3 | `GET` | `/v1/<resource>?params` | Search/list … | Bearer JWT |
| 4 | `WS` | `/v1/<resource>/stream` | Real-time … | Bearer JWT |

Then expand **each endpoint** as a card using this format:

---
**`POST /v1/<resource>`** — _one-line purpose_

Request:
```json
{
  "field1": "string",
  "field2": 123
}
```

Response `200`:
```json
{
  "id": "uuid",
  "status": "created"
}
```

Error cases: `400 Bad Request` (validation), `409 Conflict` (duplicate), `429 Too Many Requests`

---

Rules:
- Keep request/response examples tight — 3–6 fields, no exhaustive schemas
- Note the single most important error case per endpoint
- For streaming endpoints (SSE/WebSocket), show the event message shape, not HTTP req/res

---

### Phase 4 — High-Level Architecture (15–20 min)

Always render a Mermaid `graph LR` diagram for the architecture. Adapt the template below — add, remove, or rename nodes to match the system. Keep it to 10–15 nodes max; move per-service detail into deep dives.

```mermaid
graph LR
    Client(["Client\n(Web / Mobile)"])
    CDN["CDN\n(CloudFront)"]
    GW["API Gateway\n(Auth · Rate Limit · Route)"]
    LB["Load Balancer"]

    subgraph Services
        SvcA["Service A"]
        SvcB["Service B"]
        SvcC["Service C"]
    end

    subgraph Data
        DB[("Primary DB\n(Postgres)")]
        Cache[("Cache\n(Redis)")]
        Search[("Search\n(Elasticsearch)")]
        Blob[("Object Store\n(S3)")]
    end

    Queue[["Message Queue\n(Kafka / SQS)"]]
    Worker["Background Workers"]

    Client -->|"HTTPS"| CDN
    CDN -->|"cache miss"| GW
    GW --> LB
    LB --> SvcA & SvcB & SvcC
    SvcA --> DB & Cache
    SvcB --> Search
    SvcC --> Blob
    SvcA -->|"publish"| Queue
    Queue -->|"consume"| Worker
    Worker --> DB
```

Replace `Service A/B/C` with the actual services for the question (e.g. EventService, BookingService, SearchService). Label edges with the protocol or action where it adds clarity.

**Components to consider:**
- **API Gateway**: auth, rate limiting, routing, SSL termination
- **CDN**: static assets, read caching at edge
- **Load Balancer**: L7 routing, health checks, sticky sessions if needed
- **Microservices vs Monolith**: justify split — split only when scale or team justifies it
- **Message Queue (Kafka/SQS)**: async decoupling, fan-out, event sourcing, retry
- **Cache (Redis/Memcached)**: read-through, write-through, write-behind, cache-aside patterns
- **Search Service**: Elasticsearch or Typesense for full-text
- **Notification Service**: push, email, SMS via third-party (FCM, SNS, Twilio)
- **Object Storage**: S3-compatible for media/files
- **CDN for media**: CloudFront, Fastly for video/image delivery

Walk through each functional requirement end-to-end through the architecture.

---

### Phase 5 — Deep Dives (15–20 min)

Pick **2–3 hard problems** that are central to this system. For each, show evolution from naive → good → great:

**Deep Dive Template:**
```
Problem: <what makes this hard>
Naive solution: <simplest approach> — drawback: <why it fails at scale>
Good solution: <intermediate approach> — drawback: <remaining limitation>
Great solution: <production-grade approach> — trade-off: <cost/complexity>
```

For each deep dive that involves a multi-step request flow, render a Mermaid `sequenceDiagram` showing the critical path through the system. Keep it to the 5–8 most meaningful steps — omit retries and error branches unless they are the point of the deep dive.

```mermaid
sequenceDiagram
    actor User
    participant GW as API Gateway
    participant Svc as Service
    participant Lock as Redis (Lock)
    participant DB as Database
    participant Queue as Kafka

    User->>GW: POST /v1/resource
    GW->>Svc: forward request + auth context
    Svc->>Lock: SETNX lock_key TTL=30s
    alt lock acquired
        Svc->>DB: BEGIN; UPDATE status='reserved'; COMMIT
        Svc->>Queue: publish ResourceReserved event
        Svc-->>User: 200 OK { reservationId }
    else lock contended
        Svc-->>User: 409 Conflict { retryAfterMs }
    end
```

Replace actors, participants, and steps to match the system. Use `alt/else` blocks to show the key branching decision in the flow.

**Common deep-dive topics by system type:**

*Consistency & Concurrency:*
- Ticket reservation / inventory decrement → distributed locks (Redis SETNX + TTL), optimistic locking, MVCC
- Idempotency keys for payments → dedup table, exactly-once semantics
- Distributed transactions → 2PC, Saga pattern, outbox pattern

*Scale & Performance:*
- Database sharding → by userID (hot user problem) vs by entityID (balanced) vs by hash
- Read replicas → eventual consistency lag, replica lag monitoring
- CQRS → separate read/write models, event sourcing
- Fan-out on write vs pull on read → trade-off at celebrity/whale user scale

*Real-Time:*
- WebSocket vs SSE vs Long Polling → choose based on bidirectionality need
- Pub/Sub with Redis or Kafka → delivery guarantees, consumer groups
- Virtual waiting queue → Redis sorted set + SSE admission

*Search:*
- Full-text: PostgreSQL GIN indexes → Elasticsearch inverted index → Typesense
- Geo-search: PostGIS, geohash, Elasticsearch geo_point
- Autocomplete: trie in Redis, Elasticsearch prefix queries, edge ngrams
- Sync CDC: Debezium → Kafka → Elasticsearch consumer

*Feed & Ranking:*
- Fan-out on write (push model): pre-compute feeds in Redis, expensive for celebrities
- Fan-out on read (pull model): cheap writes, expensive reads, merge at query time
- Hybrid: push for regular users, pull for celebrities (>10K followers threshold)

*Rate Limiting:*
- Token bucket, leaky bucket, sliding window counter, fixed window
- Distributed: Redis INCR + TTL, sliding window with sorted sets
- Global vs per-user vs per-IP limiting

*Media & File Handling:*
- Chunked upload to object store, pre-signed URLs, resumable uploads
- Transcoding pipeline: upload → queue → worker → output variants → CDN invalidate
- Deduplication: content hash (MD5/SHA256) → compare before storing

*Deduplication:*
- Exactly-once message processing: idempotency key + Redis/DB dedup table
- File deduplication: content hash, bloom filter pre-check, chunk-level dedup (Rabin fingerprinting)

*Distributed Coordination:*
- Leader election: ZooKeeper, etcd, Redis SETNX
- Distributed locks: Redlock algorithm
- Consistent hashing: for cache and shard assignment

---

### Phase 6 — Operational Maturity (required at senior level)

Cover these briefly:

**Observability:**
- Metrics: QPS, error rate, P99 latency, cache hit rate, queue depth (Prometheus + Grafana)
- Logging: structured JSON logs, correlation IDs, distributed tracing (OpenTelemetry)
- Alerting: SLO-based alerts, burn rate alerts

**Failure Modes & Mitigations:**
- DB primary failure → auto-failover with replica promotion
- Cache stampede → mutex lock, probabilistic early expiration, request coalescing
- Thundering herd → jitter on retries, circuit breaker (exponential backoff)
- Hot partition → add prefix to shard key, adaptive partitioning

**Deployment:**
- Blue-green or canary deployment for zero-downtime
- Feature flags for gradual rollout
- DB migrations: backward-compatible, expand-contract pattern

**Cost Reasoning (now table stakes in 2026):**
- Identify the top 2 cost drivers (usually storage + compute)
- Propose at least one cost optimization: spot instances, tiered storage, CDN caching, compression

---

## System-Type Playbooks

Use the matching playbook as a starting scaffold, then customize.

### Read-Heavy (YouTube, Instagram, Twitter Feed, News Aggregator)
- CDN + aggressive caching at edge
- Read replicas with acceptable eventual consistency
- Pre-compute feeds (fan-out on write for <10K followers, hybrid for celebrities)
- Object storage for media, CDN for delivery
- Horizontal scale stateless API servers behind ALB
- Deep dive: feed generation algorithm, CDN invalidation, cache eviction

### Messaging (WhatsApp, Slack, Chat)
- WebSocket servers (stateful) behind sticky load balancer
- Message store: Cassandra (write-heavy, time-ordered, append-only)
- Delivery receipts: 3-state (sent → delivered → read)
- Presence service: Redis TTL-based heartbeat
- Push notifications for offline users (APNs/FCM)
- Group messages: fan-out via Kafka topics per group
- Deep dive: offline message delivery, message ordering, encryption

### Real-Time Location (Uber, Tinder, Strava)
- Driver/user location: Redis Geo (geohash) with TTL, high-frequency writes
- Matching: geohash proximity query + filtering (age, preferences)
- Trip/session: separate service, Postgres for ACID guarantees
- Live updates: WebSocket or SSE from driver → server → rider
- Deep dive: location update frequency optimization, ETA calculation, surge pricing

### Search & Discovery (Yelp, FB Post Search, Hotel Search)
- Elasticsearch for full-text + geo search
- CDC sync (Debezium → Kafka → ES consumer) for freshness
- Typeahead: Redis trie or ES prefix completion
- Ranking: BM25 baseline → ML re-ranking (optional deep dive)
- Deep dive: search freshness vs consistency, ranking signals, faceted filters

### Booking & Inventory (Ticketmaster, Airbnb, OpenTable)
- Optimistic locking or distributed lock (Redis SETNX) for seat/room reservation
- TTL-based hold (15 min), cron/timer to release
- Idempotency key for payment retry safety
- Separate availability cache vs source-of-truth DB
- Deep dive: double-booking prevention, seat map rendering, waiting queue

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> OnHold: user initiates booking\n(Redis lock acquired, TTL=15min)
    OnHold --> Reserved: payment succeeds
    OnHold --> Available: TTL expires or user cancels
    Reserved --> Cancelled: user cancels (refund window)
    Reserved --> Completed: event date passes
    Cancelled --> Available: refund processed
    Completed --> [*]
```

### URL Shortener / Key Generation (Bitly, Pastebin)
- Pre-generate short codes: offline key generation service (KGS) writing to "used" table
- Redirect: 301 (cache in browser) vs 302 (track analytics) — justify choice
- Analytics: async Kafka pipeline → ClickHouse/BigQuery
- Deep dive: hash collision, custom aliases, expiry

### Rate Limiter / Distributed Systems Primitives
- Token bucket or sliding window log (Redis sorted set)
- Fixed window: INCR + EXPIRE — simple but bursty at boundary
- Sliding window counter: approximation using fixed windows
- Global vs local rate limiter: local is faster, global needs Redis round-trip
- Deep dive: distributed vs centralized rate limiting, race condition at Redis, fairness

### Top-K / Trending (YouTube Top K, Twitter Trends)
- Exact: count-min sketch or Redis ZSET — memory vs accuracy trade-off
- Approximate: count-min sketch for heavy hitters
- Windowed: sliding window with Kafka streams or Flink
- Deep dive: heavy hitter algorithm, window semantics, real-time vs batch

### Distributed Cache
- Cache topology: client-side, proxy, server-side
- Eviction: LRU, LFU, TTL-based
- Cache invalidation: write-through, write-behind, write-around, cache-aside
- Cluster: consistent hashing for node assignment, virtual nodes for balance
- Deep dive: hot key problem, cache stampede, replication for HA

### Job Scheduler
- Persistent job store: Postgres with status machine (queued → running → done/failed)
- Worker pool: polling vs push with queue (SQS/Kafka)
- Heartbeat + timeout for zombie detection
- Priority queues, retry with exponential backoff
- Deep dive: exactly-once execution, distributed cron, job dependency DAG

```mermaid
stateDiagram-v2
    [*] --> Queued: job submitted
    Queued --> Running: worker claims job\n(optimistic lock on row)
    Running --> Completed: success
    Running --> Failed: unrecoverable error
    Running --> Queued: heartbeat timeout\n(zombie detection, retries < max)
    Failed --> Queued: manual retry or\nauto-retry with backoff
    Completed --> [*]
    Failed --> [*]: max retries exceeded\n(dead-letter queue)
```

### Metrics Monitoring (Prometheus-style, Datadog)
- Collection: pull (Prometheus scrape) vs push (StatsD, custom agent)
- Storage: time-series DB (InfluxDB, TimescaleDB, Thanos)
- Compression: delta encoding, Gorilla compression (XOR floating point)
- Query: aggregation, downsampling for long retention
- Deep dive: high cardinality labels, alert evaluation, federation

### Web Crawler
- Frontier: URL queue (Kafka) + visited set (Redis Bloom filter or hash)
- Politeness: robots.txt parser, crawl-delay, per-domain rate limiting
- Content dedup: SimHash or MinHash for near-duplicate detection
- Scale: consistent hashing to assign URLs to workers by domain
- Deep dive: JavaScript rendering (headless Chrome), crawl trap detection, freshness vs coverage

### Ad Click Aggregator
- Ingestion: Kafka for high-throughput click events
- Stream processing: Flink/Kafka Streams for windowed aggregation
- Late arrivals: watermarking + allowed lateness
- Storage: ClickHouse or Druid for OLAP queries
- Deep dive: deduplication (click fraud), at-least-once vs exactly-once, query latency SLA

### Payment System
- Idempotency: unique idempotency key per request, dedup table
- State machine: initiated → processing → completed/failed/refunded
- Dual-write problem: outbox pattern (write to DB + outbox table in one transaction), CDC to message bus
- External PSP integration: webhooks for async status updates
- Deep dive: reconciliation, currency precision (integer cents), chargebacks

```mermaid
stateDiagram-v2
    [*] --> Initiated: API call received\n(idempotency key stored)
    Initiated --> Processing: sent to PSP
    Processing --> Completed: PSP webhook SUCCESS
    Processing --> Failed: PSP webhook FAILURE\nor timeout
    Completed --> Refunded: refund requested\n(within refund window)
    Failed --> Initiated: retry with same\nidempotency key
    Refunded --> [*]
    Completed --> [*]
    Failed --> [*]: max retries exceeded
```

---

## Company-Specific Notes

### Anthropic
Likely focus areas based on observed questions:
- **Distributed systems fundamentals**: concurrent web crawlers, thread-safe producer-consumer, distributed dedup — expect concurrency primitives (mutexes, semaphores, lock-free structures)
- **LLM-aware design**: prompt playground, desktop AI chat, prompt-sharing platform — cover model serving (vLLM, batching, KV cache), streaming token delivery (SSE/WebSocket), context window management
- **Scale & throughput**: batch image pipelines, MapReduce performance, VLIW scheduling — lean into pipeline parallelism, work stealing, backpressure
- **Reliability**: guardrails and fallback for LLM — circuit breaker, fallback models, retry with jitter, shadow mode testing
- Key trade-offs they care about: cost-per-token vs latency, GPU utilization, prompt caching strategies, streaming vs batch inference

### OpenAI
Likely focus areas based on observed questions:
- **Collaborative tools**: real-time collaborative editing (Google Docs-style), sandboxed cloud IDE — OT vs CRDT, conflict resolution, cursor presence
- **Infrastructure services**: CI/CD build caching, multi-tenant cloud IDE, CI/CD with stuck-job handling — idempotency, artifact storage, build graph, cache invalidation
- **Payments & Credits**: payment system with holds and batching, GPU credit allocator, prevent duplicate processing — idempotency keys, double-entry bookkeeping, rate limiting by credit
- **Messaging**: Slack-like multi-tenant global messaging — multi-tenancy isolation, message fanout, global delivery (Kafka geography)
- **Rate limiting**: distributed rate limiter at scale — token bucket in Redis, sliding window, global rate limiter consensus

---

## Answer Quality Calibration

| Level | What they expect |
|---|---|
| Mid (E4) | Cover all functional requirements, solve the main hard problem with a "good" solution, accept guidance |
| Senior (E5) | 60% depth / 40% breadth, proactively raise Elasticsearch, distributed locks, sharding strategies, articulate trade-offs |
| Staff (L7+) | Proactively identify problems before prompting, bring operational maturity (cost, observability, failure modes), interviewer learns something |

**Trade-off vocabulary to use:**
- "I'd choose X over Y here because at this scale, the bottleneck is Z"
- "This is a consistency vs availability trade-off — given the NFRs, I'd accept eventual consistency here"
- "The naive approach works until ~10K RPS; past that we need..."
- "We could simplify by starting with a monolith and extracting this service when we hit..."

---

## Execution Instructions

When this skill is invoked with a question:

1. **Identify the system archetype** from the playbooks above. A question may match multiple (e.g., Uber = real-time location + booking).

2. **Check for company context** — if the question is from the Anthropic or OpenAI list, weight the deep dives toward their known focus areas.

3. **Generate all 6 phases** in full. Do not truncate or summarize phases. Each phase should be detailed enough to study from.

4. **For deep dives**, always show the naive → good → great evolution. Pick the 2–3 hardest problems specific to this system (not generic ones).

5. **End with a "Key Insights" section** — 3–5 bullet points capturing the most important decisions and trade-offs, suitable for quick review before an interview.

6. **Diagrams**: Always include all three Mermaid diagram types:
   - `graph LR` in Phase 4 — component topology, customized to the system
   - `sequenceDiagram` in Phase 5 — critical-path flow for the hardest deep dive
   - `stateDiagram-v2` wherever the system has a meaningful lifecycle (booking, payment, job — use the playbook templates as a base)

7. **Format**: Use headers, tables, code blocks, and Mermaid diagrams for clarity. The output should be readable as a standalone study document and render correctly on GitHub.
   - Phase 2 **must** use the entity table format — never use flat `Entity: / Key fields: / Storage:` text blocks
   - Phase 3 **must** open with the summary table, then expand each endpoint as a card with separate Request / Response JSON blocks
