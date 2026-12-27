# Data & Caching

> Conceptual storage and state model. Physical hostnames, database names,
> connection counts, Redis database indexes, and retention day counts are
> intentionally abstracted.

## 1. Storage topology

| Store | Shape | Owned by | Characteristics |
|---|---|---|---|
| **Core Relational Cluster** | PostgreSQL cluster with per-service logical databases | Identity & API Gateway, Outbound API Service, Extension Dispatch Service, Meta Cloud Service | Runtime access through a transaction-mode connection pooler where configured; migrations use a direct connection |
| **Dedicated Chatbot DB** | Separate PostgreSQL cluster | Chatbot & Live-Inbox Service | Isolated I/O and schema lifecycle; accessed through its own transaction-mode pooler |
| **Dedicated Audit Log Store** | Embedded relational file store | Identity & API Gateway logging domain | Keeps high-volume request/error records out of the core business database |
| **Broker Redis Instance** | Redis, no eviction | All task workers and schedulers | Task broker and result backend; not a cache |
| **Cache & Pub/Sub Redis Instance** | Redis, LRU eviction | Gateway, domain services, real-time consumers | Read-through caches, channel layers, short-lived locks, dedupe keys, pacing state, log pub/sub |
| **Media & File Volume** | Shared volume | Media & File Service | Uploaded files, generated reports, backup exports |
| **Session Volume** | Shared volume | Go Session Bridge Service | Per-account session stores and downloaded media |
| **Backup Volume** | Shared volume | Identity & API Gateway backup domain | Local backup archives; optional object-storage replication |

## 2. Relational split and connection pooling

### 2.1 Core Relational Cluster

The core cluster hosts multiple logical databases rather than a single shared
schema:

- Gateway domain: accounts, companies, departments, roles, subscriptions,
  service configuration, per-account API credentials, backup records.
- Outbound API domain: per-recipient send logs and dispatch metadata.
- Extension domain: extension campaign processes and send logs.
- Meta domain: template/bulk campaign state, onboarding runs, onboarding steps,
  webhook debug events, and retry queues.

Each service owns its logical database and does not query another service's
tables directly. Cross-domain state is propagated through signed internal
endpoints or asynchronous worker updates.

### 2.2 Dedicated Chatbot DB

The chatbot and inbox domain has a dedicated PostgreSQL cluster because its
working set is different from the transactional account/campaign workload:

- flow trees and blocks,
- customer flow state,
- rooms and tickets,
- message chat records,
- quick replies and staff connection events,
- periodic task state.

This isolation prevents long-running inbox queries and high-frequency flow
updates from competing with gateway authentication or campaign metadata.

### 2.3 Transaction-mode connection pooler

Runtime relational traffic from the gateway and chatbot services is multiplexed
through a transaction-mode connection pooler. This keeps database connection
counts stable under high worker and web concurrency.

Two consequences are treated as hard rules:

1. **Migrations bypass the pooler.** Transaction pooling is incompatible with
   session-level DDL assumptions. Schema changes connect directly to the owning
   cluster.
2. **Session state must be safe across transactions.** Services avoid relying on
   session-scoped database features and keep connection health checks enabled.

## 3. Dual Redis isolation

WHSender runs two independent Redis instances instead of one shared instance.
The split is deliberate and is documented as an ADR.

### 3.1 Broker Redis Instance

- Role: task broker and result backend for every worker pool and scheduler.
- Eviction: disabled (`noeviction`) so queued work cannot be silently dropped.
- Data gravity: ephemeral operational state; persistence is intentionally not a
  durability guarantee.
- Failure mode: if this instance is unavailable, new asynchronous work cannot
  be dispatched, but synchronous reads/writes continue where independent.

### 3.2 Cache & Pub/Sub Redis Instance

- Role: caches, WebSocket channel layers, log streaming, short-lived locks,
  deduplication keys, and campaign pacing state.
- Eviction: LRU-style policy because losing a cache entry only causes a
  recompute or a lost optimization.
- Logical partitioning: services use isolated logical slots/namespaces so a
  cache clear in one domain does not flush another domain's coordination keys.
- Failure mode: degraded performance or lost transient dedupe/locks, but
  durable business state remains in PostgreSQL.

### 3.3 What lives in cache/pub-sub Redis

| Category | Examples | Lifetime |
|---|---|---|
| **Service caches** | Service endpoint config, account/company lookups, template metadata | Short TTL with explicit invalidation |
| **WebSocket channel layers** | Inbox groups, system-log groups, service-log groups | Ephemeral |
| **Short-lived locks** | Onboarding step lock, inbound webhook in-flight lock | Seconds to a small number of minutes |
| **Deduplication markers** | Delivered webhook set, processed message IDs | Bounded retention |
| **Pacing state** | Per-company cooldown, strike counters, adaptive health | Minutes, with decay |
| **Log pub/sub** | Service log records published to the log receiver | Real-time stream |

## 4. Dedicated audit log store

Request and error auditing is separated from the core business database using
an embedded relational file store owned by the gateway logging domain.

- A database router directs only logging-domain models to the dedicated log
  store.
- Access to the log store is expressed through a repository/route layer; the
  rest of the gateway does not issue ad-hoc queries against it.
- The log domain captures request metadata, error events, forwarded internal
  service logs, and service health reports.
- Log writes are not part of the business transaction path; failure to persist
  a log entry must not roll back a successful user request.

The separation protects the core cluster from bursty log volume and makes log
retention/archival an independent concern.

## 5. State ownership map

| State | Authoritative owner | How others observe or change it |
|---|---|---|
| Account, company, department, role, subscription | Identity & API Gateway | Signed internal lookup endpoints and gateway-injected context |
| API credentials and lifecycle state | Identity & API Gateway | Hashed-at-rest verification at the gateway only |
| Meta connection state | Identity & API Gateway | Meta Cloud Service pushes/clears via signed internal endpoints |
| Go session connection state | Go Session Bridge Service volume | Bridge pushes verified state updates to the gateway; gateway can request connect/disconnect/rebuild |
| Meta webhook dedupe and in-flight locks | Cache & Pub/Sub Redis | Meta Cloud Service workers |
| Bulk campaign progress and retry records | Meta Cloud Service database | Workers update counters/status; console reads through the gateway |
| Chatbot flow definitions and customer state | Dedicated Chatbot DB | Chatbot service and workers only |
| Rooms, tickets, live messages | Dedicated Chatbot DB | Chatbot service, WebSocket consumers, inbox APIs |
| Uploaded media and report files | Media & File Service volume | Signed upload/download contracts and public file routes where allowed |
| Backups | Backup volume and optional object storage | Gateway backup domain |

## 6. Caching and invalidation patterns

- **Read-through caches** keyed by stable identity (account, company,
  department, service configuration). Writes invalidate or refresh affected
  keys explicitly.
- **Cache warmup** primes service-routing configuration during startup so the
  gateway can route without waiting for first-request misses.
- **Coordination keys are not caches.** Locks, dedupe markers, and cooldown
  counters have explicit TTLs and are not evicted arbitrarily by cache churn in
  other namespaces.
- **Authoritative writes first.** Durable state is written to PostgreSQL before
  transient cache/pacing state is updated; recovery paths can rebuild caches
  from the database.

## 7. Migration and schema rules

1. Each service ships migrations for the data it owns.
2. Gateway and chatbot migrations connect directly to their clusters, bypassing
   transaction-mode poolers.
3. A logical database created for a newly introduced service must be created
   idempotently by deployment initialization before the service starts.
4. Cross-service schema changes are rolled out in backward-compatible order:
   add nullable fields / new records first, then update consumers, then remove
   old assumptions in a later release.

## 8. Related reading

- [System Overview](system-overview.md)
- [ADR-002 — Pooling & Chatbot DB Split](../05-adrs/ADR-002-pgbouncer-and-chatbot-db-split.md)
- [ADR-006 — SQLite Log Router Separation](../05-adrs/ADR-006-sqlite-log-router-separation.md)
- [Backup, Restore & Retention](../04-operations/backup-restore-and-retention.md)
