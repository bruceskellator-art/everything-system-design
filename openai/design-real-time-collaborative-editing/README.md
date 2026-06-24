# Design: Real-Time Collaborative Editing

> Target: OpenAI FDE/SWE Interview — Staff/Senior level
> Archetype: Real-Time Collaborative Tool (Google Docs-style)

---

## Phase 1 — Problem Clarification & Scoping

### What the System IS

A real-time collaborative text editor that allows multiple users to simultaneously edit a shared document, with all changes propagated to every connected participant within milliseconds, while preserving document consistency and intent even under concurrent conflicting edits.

---

### Functional Requirements

**In Scope (top 5):**

1. **Concurrent editing** — Multiple users can edit the same document simultaneously; changes from all users are visible in near-real-time (<100ms local echo, <500ms remote propagation).
2. **Conflict resolution** — Concurrent edits that conflict (e.g., two users inserting at the same position) are resolved deterministically without data loss.
3. **Cursor & presence** — Each connected user's cursor position and selection range is visible to other collaborators in real-time.
4. **Document persistence** — Document state is durably saved; users can close and reopen a document and see the latest version.
5. **Session & access control** — Documents are owned by users; collaborators can be invited with viewer or editor roles.

**Explicitly Out of Scope:**
- Rich media embedding (images, tables, spreadsheets)
- Version history / full revision diff UI (can mention as extension)
- Comments and suggestion mode
- Offline-first (airplane mode) full sync
- Mobile native apps
- AI-assisted writing features

---

### Non-Functional Requirements

| Axis | Requirement | Concrete Target |
|---|---|---|
| Scale | DAU, concurrent sessions | 10M DAU; 500K concurrent editing sessions at peak |
| Latency | Local echo (optimistic); remote propagation | Local: <30ms; Remote P99: <200ms end-to-end |
| Availability | Uptime | 99.99% (4 nines); ~52 min/year downtime budget |
| Consistency | Edit convergence | Strong eventual consistency — all replicas converge to identical state given same set of operations |
| Durability | Data loss tolerance | Zero data loss; operations must be persisted before ACK to client |
| Real-time transport | Protocol | WebSocket (bidirectional, persistent) |
| Read/Write ratio | Character-level ops | Approximately 1:1 during active editing sessions; 10:1 at document load |

---

### Capacity Estimation

**Assumptions:**
- 10M DAU, 5% concurrently active = 500K concurrent sessions
- Average document edit session: 30 minutes, ~2 ops/second (keystrokes)
- Average operation payload: 200 bytes (op type, position, content, metadata)
- Average document size at rest: 50 KB

**Operations throughput:**
```
Write QPS  = 500K sessions × 2 ops/sec = 1M ops/sec (peak)
Read QPS   = document loads ≈ 10M DAU × 5 loads/day / 86400 ≈ 578 RPS (trivial vs op stream)
```

**Storage:**
```
Operations log  = 1M ops/sec × 200 bytes × 86400 sec/day = ~17 TB/day (hot ops)
  → Compact to snapshots: retain raw ops for 7 days = ~120 TB rolling
Document snapshots = 10M docs × 50 KB = 500 GB (cold)
Presence/cursor state = ephemeral, in-memory only
```

**Bandwidth:**
```
Inbound  = 1M ops/sec × 200 bytes = 200 MB/s
Outbound = fanout to avg 3 other collaborators = 600 MB/s
Total    ≈ 800 MB/s sustained, ~2 GB/s peak
```

**Compute:**
```
WebSocket servers: 500K connections / 10K conn-per-server = 50 servers (baseline)
Op processing: 1M ops/sec → 100 app servers at 10K ops/sec each (generous headroom)
```

---

## Phase 2 — Core Entities & Data Model

| Entity | Key Fields | Storage | Rationale |
|--------|-----------|---------|-----------|
| `Document` | `doc_id`, `owner_id`, `title`, `access_level`, `created_at`, `updated_at` | PostgreSQL | Low write rate, needs ACID for ownership and permission changes |
| `DocumentSnapshot` | `snapshot_id`, `doc_id`, `version`, `content`, `created_at` | Object Store (S3/GCS) | Large blobs written infrequently; cheap at scale, served via CDN |
| `Operation` | `op_id`, `doc_id`, `session_id`, `version`, `op_type`, `position`, `content`, `timestamp` | Cassandra | Append-only, time-ordered, massive write throughput; partitioned by `doc_id` |
| `User` | `user_id`, `email`, `display_name`, `avatar_url`, `created_at` | PostgreSQL | Low-cardinality, relational ownership and permissions, needs ACID |
| `Collaborator` | `doc_id`, `user_id`, `role`, `invited_at`, `invited_by` | PostgreSQL | Small join table with foreign key integrity against `Document` and `User` |
| `Session` | `session_id`, `doc_id`, `user_id`, `websocket_server_id`, `cursor_position`, `last_heartbeat` | Redis | Ephemeral with TTL-based expiry (30s without heartbeat); sub-ms reads for presence broadcast |

`Document` and `Collaborator` are tightly coupled — every permission check joins these two tables, so co-locating them in PostgreSQL avoids cross-store lookups on the read path. `Operation` references `doc_id` as its Cassandra partition key, meaning the hot path (op persist → snapshot catch-up) never touches PostgreSQL. `Session` is intentionally non-durable: if Redis restarts, sessions are rebuilt on the next client heartbeat, which happens within 30 seconds.

---

## Phase 3 — API Design

### Summary

| # | Method | Path | Purpose | Auth |
|---|--------|------|---------|------|
| 1 | `POST` | `/v1/documents` | Create a new empty document | Bearer token |
| 2 | `GET` | `/v1/documents/:doc_id` | Fetch document metadata and snapshot pointer | Viewer or editor |
| 3 | `POST` | `/v1/documents/:doc_id/collaborators` | Invite a collaborator with a role | Owner only |
| 4 | `GET` | `/v1/documents/:doc_id/operations` | Fetch ops since a given version (catch-up) | Viewer or editor |
| 5 | `WS` | `/v1/documents/:doc_id/session` | Real-time editing session | Bearer token (upgrade header) |

---

**`POST /v1/documents`** — _Create a new empty document at version 0_

Request:
```json
{
  "title": "Untitled Document",
  "access_level": "private"
}
```

Response `201`:
```json
{
  "doc_id": "d1a2b3c4-...",
  "title": "Untitled Document",
  "owner_id": "u9f8e7d6-...",
  "created_at": "2026-06-24T10:00:00Z"
}
```

Error cases: `400` (invalid access_level), `401` (missing token)

---

**`GET /v1/documents/:doc_id`** — _Fetch document metadata, latest snapshot URL, and collaborator list_

Response `200`:
```json
{
  "doc_id": "d1a2b3c4-...",
  "title": "Q3 Planning",
  "latest_version": 5000,
  "snapshot_url": "https://cdn.example.com/snapshots/d1a2b3c4/v5000",
  "collaborators": [
    { "user_id": "u9f8e7d6-...", "role": "owner" }
  ]
}
```

Error cases: `401`, `403` (insufficient role), `404`

---

**`POST /v1/documents/:doc_id/collaborators`** — _Invite a user as viewer or editor_

Request:
```json
{
  "user_id": "uaabbcc-...",
  "role": "editor"
}
```

Response `201`:
```json
{
  "doc_id": "d1a2b3c4-...",
  "user_id": "uaabbcc-...",
  "role": "editor",
  "invited_at": "2026-06-24T10:05:00Z"
}
```

Error cases: `400` (invalid role), `401`, `403` (non-owner), `409` (already a collaborator)

---

**`GET /v1/documents/:doc_id/operations?since_version=N`** — _Fetch delta ops since a snapshot version for catch-up on reconnect_

Response `200`:
```json
{
  "operations": [
    {
      "op_id": "op-uuid-...",
      "version": 5001,
      "op_type": "insert",
      "position": 42,
      "content": "hello",
      "client_id": "c-uuid-..."
    }
  ]
}
```

Error cases: `400` (missing since_version), `401`, `403`

---

**`WS /v1/documents/:doc_id/session`** — _Persistent WebSocket session for real-time editing and presence_

Upgrade: `Authorization: Bearer <token>`

Client → Server messages:
```json
{ "type": "op", "client_id": "c-uuid-...", "doc_version": 42, "op": { "op_type": "insert", "position": 100, "content": "e" } }
{ "type": "cursor", "position": 100, "selection_range": [95, 100] }
{ "type": "heartbeat" }
```

Server → Client messages:
```json
{ "type": "op_ack", "op_id": "op-uuid-...", "server_version": 47 }
{ "type": "op_broadcast", "op_id": "op-uuid-...", "server_version": 47, "client_id": "c-uuid-...", "op": { "op_type": "insert", "position": 105, "content": "e" } }
{ "type": "presence_update", "sessions": [{ "user_id": "u9f8e7d6-...", "cursor_position": 87, "color": "#e63946" }] }
{ "type": "error", "code": "insufficient_permissions", "message": "Editor role required to submit ops" }
```

---

## Phase 4 — High-Level Architecture

```mermaid
graph LR
    Client(["Client\n(Web Browser)"])
    GW["API Gateway\n(Auth · Rate Limit · Route)"]
    DocAPI["Document API\n(REST — metadata/ACL)"]
    CollabSvc["Collab Service\n(WebSocket — op processing)"]
    PresenceSvc["Presence Service\n(cursor fanout)"]
    OpStore[("Operation Log\n(Cassandra)")]
    DocDB[("Document DB\n(PostgreSQL)")]
    SnapStore[("Snapshot Store\n(S3)")]
    Redis[("Session/Presence\n(Redis Pub/Sub)")]
    Kafka[["Operation Bus\n(Kafka)"]]
    SnapshotWorker["Snapshot Worker\n(checkpoint ops → S3)"]

    Client -->|"HTTPS REST"| GW
    Client -->|"WSS persistent"| GW
    GW -->|"REST"| DocAPI
    GW -->|"WebSocket"| CollabSvc
    DocAPI --> DocDB
    DocAPI --> SnapStore
    CollabSvc -->|"persist op"| OpStore
    CollabSvc -->|"publish transformed op"| Kafka
    CollabSvc <-->|"presence read/write"| Redis
    CollabSvc <-->|"cross-server fanout"| Redis
    Kafka -->|"consume"| CollabSvc
    Kafka -->|"consume"| SnapshotWorker
    SnapshotWorker -->|"write snapshot"| SnapStore
    SnapshotWorker -->|"update version"| DocDB
    PresenceSvc <-->|"subscribe"| Redis
```

### Component Roles

| Component | Role |
|---|---|
| **API Gateway** | TLS termination, JWT validation, rate limiting (per-user and per-doc), WebSocket upgrade routing |
| **Document API** | REST service for document CRUD, collaborator management, snapshot URL generation (pre-signed S3) |
| **Collab Service** | Stateful WebSocket servers; receives raw client ops, applies OT/CRDT transformation, sequences ops with server version, persists to Cassandra, publishes to Kafka, fans out to other clients on same doc |
| **Presence Service** | Lightweight Redis Pub/Sub subscriber; receives cursor events from Collab Service, broadcasts presence updates to all sessions on the same document |
| **Operation Log (Cassandra)** | Append-only, time-ordered log of all operations per document; partitioned by doc_id; used for catch-up on reconnect and snapshot generation |
| **Document DB (PostgreSQL)** | Metadata, ACL, latest snapshot version pointer; ACID for ownership and permission operations |
| **Snapshot Store (S3)** | Full document state snapshots (serialized OT document or CRDT state); checkpointed every 500 ops or 5 minutes |
| **Redis Pub/Sub** | Cross-server message routing — if Client A and Client B are connected to different Collab Service instances, Redis pub/sub on channel `doc:{doc_id}` routes transformed ops between servers; also stores ephemeral session/presence state |
| **Kafka Operation Bus** | Durable async pipeline for downstream consumers (snapshot worker, analytics, audit log); decouples latency-critical op processing from heavy background work |
| **Snapshot Worker** | Consumes from Kafka; periodically applies N accumulated operations onto the last snapshot to produce a new checkpoint; writes back to S3 and updates the version pointer in PostgreSQL |

---

### End-to-End Flow per Functional Requirement

**FR1 — Concurrent editing:**
Client types a character → sends `{type:"op", doc_version:42, op:{insert, pos:100, char:"e"}}` over WebSocket → Collab Service receives op → transforms it against any concurrent ops since version 42 (OT) → assigns server_version 47 → persists to Cassandra → publishes transformed op to Redis channel `doc:{doc_id}` → all other Collab Service instances subscribed to that channel receive it → they forward it to their locally connected clients via WebSocket → clients apply the remote op to their local document state.

**FR2 — Conflict resolution:**
Handled inside the Collab Service's OT transformation engine (detailed in Deep Dive 1). The server is the authority — it serializes all concurrent ops into a total order, transforms each against the ops it missed, and broadcasts the transformed version. All clients converge to the same state.

**FR3 — Cursor & presence:**
Client sends `{type:"cursor", position:100, selection_range:[95,100]}` → Collab Service writes to Redis hash `presence:{doc_id}:{session_id}` with TTL 30s → publishes to Redis channel `presence:{doc_id}` → all Collab Service instances subscribed forward presence_update to their clients.

**FR4 — Document persistence:**
Ops are persisted to Cassandra synchronously before ACK. Snapshot Worker checkpoints full state to S3 every 500 ops. On document open, client fetches latest snapshot from S3 via pre-signed URL (served from Document API), then fetches ops since that snapshot version via `GET /v1/documents/:id/operations?since_version=N` to catch up to latest.

**FR5 — Session & access control:**
JWT validated at API Gateway on HTTP upgrade. Document API enforces role checks on REST endpoints. Collab Service verifies editor role before accepting `op` messages (viewers get `error: insufficient_permissions`).

---

## Phase 5 — Deep Dives

### Deep Dive 1 (Hardest): Conflict Resolution — OT vs CRDT

**Problem:** Two users simultaneously edit overlapping regions of a document. Without coordination, applying both changes independently leads to divergent, inconsistent document states. The core challenge is designing a convergence algorithm that is correct, performant, and implementable.

---

**Naive Solution — Last Write Wins (LWW)**

Each op carries a timestamp. When the server receives concurrent ops, whichever arrives last overwrites the other.

Drawback: Causes silent data loss. If User A inserts "hello" at position 10 and User B inserts "world" at position 10 simultaneously, LWW discards one insertion entirely. Unacceptable for a document editor.

---

**Good Solution — Operational Transformation (OT)**

OT is the algorithm used by Google Docs. The key insight: when a concurrent op arrives at the server that was generated against an older document version, transform its positional indices against all ops that happened between that old version and now before applying it.

**OT Mechanics:**
```
Op A (from User A): Insert("hello", position=10)  [generated at server_version=5]
Op B (from User B): Insert("world", position=10)  [generated at server_version=5]

Server receives Op A first → applies it → server_version becomes 6
Server receives Op B → it was generated at version 5, server is now at 6
  → Transform B against A: Op A inserted 5 chars at pos 10
  → B's position 10 is now after A's insertion → B becomes Insert("world", position=15)
  → Apply transformed B → server_version becomes 7

Result: Document contains "helloworld" at positions 10–19. No data lost. ✓
```

The transformation function `T(op1, op2)` must satisfy the **TP1 (transformation property 1)**:
```
apply(apply(D, op1), T(op2, op1)) == apply(apply(D, op2), T(op1, op2))
```
For text operations (insert/delete/retain), this is proven to hold under a centralized server model.

**Architecture:** The server is the single sequencer. Every op arrives at the Collab Service with the client's `doc_version` at the time of generation. The server transforms the op against all ops since that version, applies it, assigns a new monotonic `server_version`, and broadcasts the result.

**Drawback of pure OT:** Complex to implement correctly for non-character-level structures (lists, trees). The transformation functions must cover all op-pair combinations. Historically, subtle bugs in OT implementations (e.g., Jupiter/dOPT divergence) led to correctness issues. Also, OT requires a centralized server to serialize operations — multi-master OT is unsolved.

---

**Great Solution — CRDT (Conflict-free Replicated Data Types)**

CRDTs take a different approach: instead of transforming positional indices, assign each character a globally unique, immutable identity and a logical position that never changes even as surrounding content shifts.

**RGA (Replicated Growable Array) CRDT for text:**
- Each character is assigned a unique ID: `(lamport_timestamp, site_id)` — globally unique and totally ordered.
- Insertions are relative to a predecessor character's ID, not an integer index: `Insert(char='e', after=char_id('l'))`.
- Deletes mark a character as a tombstone (logically deleted, physically retained until GC).
- Two concurrent insertions after the same character are ordered by their IDs deterministically.

```
User A generates: Insert(char='X', after=char_7, id=(ts=10, site=A))
User B generates: Insert(char='Y', after=char_7, id=(ts=10, site=B))

Both arrive at both clients in any order.
Both clients resolve ordering by ID: (10, 'A') < (10, 'B') by site_id lexicographic order.
Result: both clients produce ...char_7, X, Y... regardless of arrival order. ✓
```

**Why CRDTs are "Great" for this system:**
1. No server transformation step needed — clients can apply ops in any order and converge.
2. Enables truly peer-to-peer or multi-master architectures.
3. More amenable to offline editing (accumulate ops, sync on reconnect).
4. Modern implementations (Yjs, Automerge) are battle-tested in production (Linear, Liveblocks, Notion).

**Trade-off:** CRDT state can grow large (tombstones accumulate). GC of tombstones requires coordination (can't GC a tombstone until all clients have seen the deletion). Memory overhead is ~3–5x raw text size in the worst case. For very large documents (1MB+), this matters.

**Decision for this system:** Use **CRDT (Yjs/YATA algorithm)** as the document model because:
- It simplifies server logic (no per-op transformation function library).
- It supports the future roadmap of offline editing.
- Yjs specifically uses a fractional indexing scheme with extremely compact binary encoding (Y-encoded updates are ~30% smaller than equivalent OT messages).
- Server still acts as a relay + persistence layer but does not need to be in the critical transformation path.

---

**Critical Path Sequence Diagram — CRDT Op Processing**

```mermaid
sequenceDiagram
    actor UserA as User A (Client)
    actor UserB as User B (Client)
    participant CollabA as Collab Server A
    participant Redis as Redis Pub/Sub
    participant CollabB as Collab Server B
    participant Cassandra as Operation Log

    Note over UserA,UserB: Both connected to different Collab Server instances

    UserA->>CollabA: WS: {type:"op", crdt_update: <Yjs binary>}
    CollabA->>Cassandra: INSERT op (doc_id, version=seq.next(), update_bytes)
    Cassandra-->>CollabA: ACK persisted

    CollabA-->>UserA: {type:"op_ack", server_version: 43}
    CollabA->>Redis: PUBLISH doc:doc_123 {server_version:43, crdt_update: <bytes>, client_id: A}

    Redis->>CollabB: deliver published message

    alt User B is connected to CollabB
        CollabB->>UserB: WS: {type:"op_broadcast", server_version:43, crdt_update: <bytes>}
        UserB->>UserB: Apply CRDT update to local Yjs doc\n(merges deterministically)
        UserB-->>CollabB: WS: {type:"op", crdt_update: <concurrent Yjs update>}
        CollabB->>Cassandra: INSERT op (doc_id, version=44, update_bytes)
        CollabB->>Redis: PUBLISH doc:doc_123 {server_version:44, crdt_update: <bytes>, client_id: B}
        Redis->>CollabA: deliver message
        CollabA->>UserA: WS: {type:"op_broadcast", server_version:44, crdt_update: <bytes>}
        UserA->>UserA: Apply CRDT update (Yjs merges, no conflict)
    else User B is offline / reconnecting
        CollabB->>CollabB: no active session for User B
        Note over CollabB: Op remains in Cassandra log
        UserB->>CollabA: WS reconnect, sends {since_version: 40}
        CollabA->>Cassandra: SELECT ops WHERE doc_id=X AND version > 40
        Cassandra-->>CollabA: ops [41, 42, 43, 44]
        CollabA->>UserB: send catch-up ops in order
        UserB->>UserB: Apply all CRDT updates\n(Yjs merges deterministically regardless of order)
    end
```

---

### Deep Dive 2: WebSocket Server Scalability & Cross-Server Fanout

**Problem:** WebSocket connections are stateful and persistent. A single document's collaborators will be spread across multiple Collab Service instances (they connect to whatever server they're load-balanced to). When User A's op arrives at Server 1, Server 2 and Server 3 also need to forward it to their clients editing the same document.

**Naive Solution — Sticky Sessions**

Configure the load balancer to route all clients editing `doc_id=X` to the same server instance (session affinity by `doc_id`).

Drawback: A single server becomes a hot spot for popular documents. If that server fails, all sessions for that document are dropped simultaneously. This also limits horizontal scaling since all traffic for one document is pinned.

**Good Solution — Redis Pub/Sub Per Document**

Each Collab Service instance subscribes to a Redis channel `doc:{doc_id}` when the first client editing that document connects to it, and unsubscribes when the last client on that document disconnects.

When a server receives an op from a client, it:
1. Persists to Cassandra.
2. Publishes the transformed op to `doc:{doc_id}` on Redis.
3. All other server instances subscribed to that channel receive the message and forward it to their local clients.

The server that received the original op also sends it back to other local clients (excluding the originator) without going through Redis.

Drawback: Redis becomes a fan-out bottleneck for documents with many collaborators (e.g., 100+ people in a public document). At 1M ops/sec with avg 3 collaborators = 3M Redis publishes/sec. Redis single-node tops out around 1M ops/sec.

**Great Solution — Redis Cluster + Consistent Hashing on doc_id**

Partition Redis pub/sub channels across a Redis Cluster using consistent hashing on `doc_id`. Each Redis shard handles a subset of documents. Collab Service instances only subscribe to the Redis shard responsible for that `doc_id`.

For extreme cases (viral document with 500+ concurrent editors), introduce a dedicated **Document Room Service** as a thin fan-out layer: it maintains a registry of `{doc_id → [server_instance_ids]}` in Redis, and the originating server sends the op directly to the other server instances via gRPC rather than through pub/sub. This eliminates the pub/sub amplification for popular documents.

**Trade-off:** The room service adds a layer of complexity and a potential single point of failure per document. Mitigate with leader election (Redis SETNX) so room ownership can transfer on failure.

---

### Deep Dive 3: Document Load, Catch-up, and Snapshot Strategy

**Problem:** When a client loads a document or reconnects after a network interruption, it needs to reconstruct the full current document state. Replaying every operation from the beginning is O(N) where N can be millions of ops for a long-lived document.

**Naive Solution — Full Op Replay**

On load, fetch all operations for `doc_id` from Cassandra ordered by version, apply them to an empty document.

Drawback: A document with 1M operations takes seconds to replay and requires transferring MBs of op data to the client. Unacceptable for load latency.

**Good Solution — Periodic Snapshots**

The Snapshot Worker listens on Kafka for op events. Every 500 ops (or every 5 minutes, whichever comes first), it:
1. Fetches the current latest snapshot from S3.
2. Applies all ops since that snapshot.
3. Writes the new snapshot (serialized Yjs document state) to S3.
4. Updates the `latest_snapshot_version` pointer in PostgreSQL.

On client load:
1. `GET /v1/documents/:id` returns `{ latest_snapshot_version: 5000, snapshot_url: "s3://..." }`.
2. Client fetches snapshot binary from S3 (served via CDN, cached at edge for read-heavy documents).
3. Client calls `GET /v1/documents/:id/operations?since_version=5000` to get the delta ops (at most 500 ops, < 100KB).
4. Client applies delta ops to the snapshot → fully caught up.

Drawback: A 500-op window still requires the snapshot worker to be healthy. If it falls behind (e.g., worker crash), the delta can grow large.

**Great Solution — Snapshot Worker with Lag Monitoring + Client-Side Compression**

Add a Kafka consumer lag metric for the snapshot worker. If lag exceeds 2000 ops, alert and auto-scale snapshot workers (they're stateless — they read from Kafka and write to S3). Each document's snapshot is keyed to `{doc_id}/{version}`, so multiple workers can snapshot different documents concurrently without contention.

Additionally, the Yjs binary encoding is already compact (~30 bytes per op compressed). For catch-up scenarios, batch the delta ops into a single WebSocket message using binary framing (protobuf or Yjs's native update format) rather than JSON — reduces catch-up payload by ~70%.

For documents that haven't been edited in >30 days, the snapshot is the only state needed; Cassandra ops beyond the last snapshot can be archived to S3 Glacier to reduce hot storage costs.

---

### Document State Machine

```mermaid
stateDiagram-v2
    [*] --> Draft: User creates document

    Draft --> Active: First collaborator joins\n(WebSocket session opened)
    Active --> Active: Ops applied, presence updated

    Active --> Idle: All collaborators disconnect\n(no active WebSocket sessions)
    Idle --> Active: Any collaborator reconnects

    Idle --> Archived: No activity for 90 days\n(background archival job)
    Archived --> Active: User opens document\n(snapshot restored from cold storage)

    Active --> Deleted: Owner deletes document
    Idle --> Deleted: Owner deletes document
    Deleted --> [*]: Data retention TTL expires\n(ops purged from Cassandra, snapshots from S3)
```

---

## Phase 6 — Operational Maturity

### Observability

**Metrics (Prometheus + Grafana):**
- `collab_op_processing_latency_ms` (P50, P99, P999) — per Collab Service instance
- `collab_active_sessions_total` — gauge, per server and global
- `collab_ops_per_second` — rate per doc_id bucket (top-K docs)
- `redis_pubsub_lag_ms` — time between publish and subscriber receive
- `cassandra_write_latency_ms` (P99) — critical path for op persistence
- `snapshot_worker_lag_ops` — Kafka consumer lag for snapshot worker; alert if >2000
- `websocket_connection_errors_total` — labeled by error type (auth, rate_limit, server_error)
- `crdt_merge_duration_ms` — time to apply a CRDT update on server

**Logging (structured JSON + OpenTelemetry):**
- Every op tagged with `trace_id`, `doc_id`, `session_id`, `server_version` — enables full op lineage tracing
- Correlation IDs flow from WebSocket message → Cassandra write → Kafka publish → downstream worker
- Sensitive content (document text) is never logged — log op metadata only

**Alerting (SLO-based):**
- SLO: 99.9% of ops acknowledged within 200ms → burn rate alert if error budget consumed >5% in 1 hour
- PagerDuty alert if snapshot worker lag >5000 ops (risk of large catch-up payloads for clients)
- Dead-letter queue alert if any op fails Cassandra write after 3 retries

---

### Failure Modes & Mitigations

| Failure | Impact | Mitigation |
|---|---|---|
| Collab Service instance crash | Connected clients lose WebSocket; session state lost | Clients auto-reconnect (exponential backoff + jitter); reconnect sends `since_version=N` to catch up; Redis session state has TTL — cleans up within 30s |
| Cassandra node failure | Op persistence may fail for 1-2 replicas | Cassandra replication factor = 3, write consistency = QUORUM (2/3); single node failure transparent to clients |
| Redis Pub/Sub failure | Cross-server fanout drops; clients on other servers don't receive broadcast ops | Clients detect missed ops via version gap in received messages → issue catch-up HTTP request; Redis Cluster with 3 shards, auto-failover via Sentinel |
| Snapshot Worker down | Catch-up delta grows large | Kafka retains messages for 7 days; worker auto-restarts via Kubernetes; alert triggers manual intervention if lag >10K ops |
| Network partition between client and server | Client accumulates unacknowledged local ops | Client CRDT buffers ops locally; on reconnect, sends all buffered ops as a single Yjs update; server merges deterministically |
| Hot document (viral doc, 500+ editors) | Redis pub/sub channel overwhelmed | Rate limit fanout at API Gateway (max 500 concurrent editors per doc); Room Service gRPC fanout for top-K documents by session count |

---

### Deployment Strategy

- **Collab Service**: Kubernetes Deployment with HPA (scale on `collab_active_sessions_total / target_sessions_per_pod = 8000`). WebSocket servers require graceful drain — in-flight sessions allowed to complete; new connections routed to healthy pods during rolling deploy.
- **Blue-Green for schema changes**: Cassandra schema migrations applied via expand-contract (add new column → dual-write → backfill → cut over → drop old column). Never alter Cassandra table structures in-place.
- **Feature flags**: New CRDT algorithm versions (e.g., Yjs update format v2) gated behind a LaunchDarkly flag; rolled out to 1% → 10% → 100% of documents over 2 weeks with automated rollback if P99 latency degrades >20%.
- **Canary deploys**: Each Collab Service release deployed to 5% of pods first; monitor `collab_op_processing_latency_ms` P99 and `websocket_connection_errors_total` for 30 minutes before full rollout.

---

### Cost Reasoning

**Top 2 Cost Drivers:**

1. **Cassandra op log storage (~120 TB rolling)**: At $0.023/GB-month on AWS (io2), raw ops storage = ~$2,760/month just for storage, plus I/O costs on heavy-write EBS volumes. Optimization: compress ops with Snappy (Cassandra native) — reduces to ~40 TB; archive ops beyond last snapshot to S3 Glacier ($0.004/GB) after 7 days → 90% storage cost reduction for the archival tier. Projected savings: ~$2,000/month.

2. **WebSocket server compute (50–100 EC2 instances)**: Long-lived WebSocket connections require always-on instances; can't scale to zero. Use a mix of On-Demand (20% for baseline) + Spot Instances (80% for burst capacity) with graceful session migration on Spot interruption (drain connections, re-route). Estimated savings: 60–70% on compute vs all On-Demand.

**Additional optimization**: S3 snapshots for documents inactive >30 days are moved to S3 Infrequent Access ($0.0125/GB vs $0.023/GB). With 70% of documents inactive at any time, this saves ~$800/month at 500 GB snapshot store.

---

## Key Insights

- **CRDT over OT for new systems**: CRDTs (specifically Yjs/YATA) eliminate the server-side transformation function complexity that makes OT error-prone, enable offline editing as a free byproduct, and produce compact binary deltas. The tradeoff (tombstone memory overhead) is manageable with periodic GC and checkpointing. For an OpenAI collaborative tool, CRDTs align better with the long-term roadmap.

- **The server is still a hub, not a peer**: Even with CRDTs, the architecture uses a centralized relay (Collab Service) for sequencing, persistence, and ACL enforcement. "Serverless CRDT" sounds elegant but abandons durability guarantees and makes access control hard. The server's role shifts from "transformer" to "sequencer + persistence + relay."

- **Op persistence before ACK is non-negotiable**: The Cassandra write must complete before the server sends `op_ack` to the client. If the server crashes after broadcasting an op but before persisting it, the state diverges between clients who received the broadcast and the durable log. Synchronous write-before-ACK at QUORUM consistency prevents this.

- **Cross-server fanout is the key scalability bottleneck**: The Redis Pub/Sub approach works well up to ~10K concurrent sessions per document. Beyond that (viral/public documents), the per-document Room Service with gRPC direct fanout is necessary. Designing the system so this escalation is additive — not a rewrite — is the architectural decision that separates senior from staff-level answers.

- **Snapshot + delta catch-up is the practical load strategy**: Serving a full document as a single snapshot from CDN (cached, cheap, fast) plus a bounded delta op list (max 500 ops, <100 KB) from the operation log gives P99 load times under 500ms regardless of document history length. The snapshot worker's health is therefore on the critical path for load latency — treat its Kafka lag as an SLO metric, not just an operational metric.
