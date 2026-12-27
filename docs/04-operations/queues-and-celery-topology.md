# Queues & Celery Topology

> Conceptual task-queue and worker-isolation model. Exact queue names, worker
> command-line flags, autoscaling numbers, prefetch values, CPU pinning, and
> scheduling intervals are intentionally omitted.

## 1. Queue design principles

WHSender uses Redis-backed task queues with a dedicated broker instance. The
topology follows four rules:

1. **Live paths are separated from bulk paths.** Inbound webhooks and
   user-facing work must not wait behind large campaigns or retry backlogs.
2. **Each domain owns its worker pool.** Outbound, extension, gateway,
   chatbot, and Meta workloads scale and fail independently.
3. **Periodic work has explicit owners.** Schedulers are lightweight processes
   that enqueue work; they do not execute long tasks themselves.
4. **Broker state is not cache state.** The broker Redis instance is configured
   without eviction so queued work cannot be silently dropped.

## 2. Logical queue families

| Queue family (conceptual) | Producer | Consumer | Workload character | Isolation goal |
|---|---|---|---|---|
| **Outbound campaign** | Outbound API Service | Outbound worker pool | Per-recipient sends, process flags | Keep API latency low; allow independent backpressure |
| **Extension campaign** | Extension Dispatch Service | Extension worker pool | Delayed/per-recipient sends | Separate from API campaign traffic |
| **Gateway/account state** | Identity & API Gateway and auxiliary workers | Dedicated worker pool | Periodic backup, retention, state maintenance | Keep long maintenance tasks off request threads |
| **Chatbot execution** | Chatbot & Live-Inbox Service | Chatbot worker pool | Periodic flows, room/ticket lifecycle, inbound helpers | Protect live inbox responsiveness |
| **Meta bulk & retries** | Meta Cloud Service | Meta bulk worker pool | Campaign pacing, retry-store recovery | Keep bulk throughput independent |
| **Meta live webhooks** | Meta Cloud Service | Dedicated live-webhook pool | Inbound event processing and forwarding | Fair scheduling and low prefetch to minimize head-of-line blocking |
| **Meta webhook retry** | Meta Cloud Service | Retry worker pool | Paced bulk retry resolution | Prevent retries from starving live events |

## 3. Worker tuning patterns

### 3.1 Dedicated live-webhook pool

The live-webhook pool is deliberately tuned differently from bulk pools:

- consumes only the live-webhook queue,
- uses a small concurrency with bounded autoscaling,
- uses minimal prefetch so a single slow task cannot reserve a large batch,
- disables unnecessary worker coordination chatter,
- enables fair scheduling so long tasks do not monopolize the pool.

This is the operational realization of the "isolated webhook queue" decision.

### 3.2 Bulk pools

Bulk pools prioritize throughput and predictable pacing:

- consumers are separated by campaign domain,
- campaign work is sharded/claimed by company/process,
- pause/cancel flags are checked frequently,
- adaptive cooldown state is shared through cache Redis, not worker memory.

### 3.3 Scheduling

Periodic schedulers enqueue:

- near-real-time account/session state flushes,
- periodic flow evaluation and room/ticket lifecycle,
- bulk campaign progress ticks,
- webhook retry selection,
- bounded backup and retention maintenance.

Exact cadences are deployment tuning parameters and are omitted from the public
showcase.

## 4. Execution flow

```mermaid
flowchart LR
    API["Domain Service API"] -->|enqueue| Broker[("Broker Redis<br/>no eviction")]
    Sched["Periodic Schedulers"] -->|enqueue| Broker
    Broker --> QLive["Live Webhook Queue"]
    Broker --> QBulk["Bulk Campaign Queue"]
    Broker --> QRetry["Retry Queue"]
    Broker --> QChat["Chatbot Queue"]
    Broker --> QOps["Gateway/State Queue"]

    QLive --> WLive["Dedicated Live Workers<br/>low prefetch • fair scheduling"]
    QBulk --> WBulk["Bulk Workers"]
    QRetry --> WRetry["Retry Workers"]
    QChat --> WChat["Chatbot Workers"]
    QOps --> WOps["Gateway/State Workers"]

    WLive --> DB[("Meta / Chatbot DBs")]
    WBulk --> DB
    WChat --> DB
    WOps --> DB
    WLive --> Cache[("Cache Redis")]
    WBulk --> Cache
```

## 5. Health monitoring and alerting

A dedicated worker health monitor runs outside the service processes and
periodically inspects the broker and worker pools.

### 5.1 What is checked

| Target | Check |
|---|---|
| **Broker** | Connection reachability and basic responsiveness |
| **Workers** | Worker ping, active queues, active tasks, pool/concurrency stats |
| **Beat schedulers** | Liveness inferred from broker reachability plus persisted schedule freshness |
| **Service endpoints** | Aggregated health summary exposed to operators |

Workers answer explicit pings; beat schedulers do not, so beat liveness uses
broker reachability and schedule-file freshness rather than `inspect()`.

### 5.2 Report and alert path

1. The monitor builds a per-worker status report: queue, active task count,
   concurrency, pool type, healthy/unhealthy.
2. It sends a **signed internal report** to the Identity & API Gateway logging
   domain. The report is stored in the audit log store and broadcast to the
   system-log console.
3. If the report contains unhealthy workers, it can trigger an operator alert
   through configured messaging/alert destinations.

The alert channel integration is deployment-specific; no provider tokens or
credentials are part of this showcase.

### 5.3 Failure handling

| Condition | Behavior |
|---|---|
| Broker unreachable | Report unhealthy; queue submission fails fast; APIs surface degraded async capability |
| Worker missing/unreachable | Report per-queue unhealthy; alive workers continue |
| Beat schedule stale | Report scheduler unhealthy; periodic tasks may lag |
| Health monitor unreachable | Gateway health view retains last known report; monitor restarts automatically |
| Signed report rejected | Investigate shared secret/allow-list; do not accept unsigned reports |

## 6. Scaling and backpressure

- Scale each worker pool independently according to queue depth and latency.
- Cap bulk concurrency to protect databases and third-party rate limits.
- Keep live-webhook concurrency small and isolated so bursty bulk work cannot
  delay inbound customer messages.
- Use campaign pause/resume/cancel to shed load at the business level.
- Monitor retry-store growth; sustained growth indicates a downstream
  dependency or configuration issue rather than a normal steady state.

## 7. Operational rules

1. Never share one queue between live user events and bulk campaigns.
2. Never configure eviction on the broker instance.
3. Keep task payloads small; reference durable records by identifier rather
   than embedding large payloads.
4. Make tasks idempotent where retries are expected (webhook forwarding,
   account-state sync, campaign recipient updates).
5. Draining workers before maintenance must follow the documented order in
   [Backup, Restore & Retention](backup-restore-and-retention.md).
6. New queues must be added to worker health monitoring and drain tooling.

## 8. Related reading

- [ADR-001 — Dual Redis Isolation](../05-adrs/ADR-001-dual-redis-isolation.md)
- [ADR-004 — Isolated Meta Webhook Queue](../05-adrs/ADR-004-isolated-meta-webhook-queue.md)
- [Messaging & Chatbot Flow](../02-flows/messaging-and-chatbot-flow.md)
- [Observability & Logging](observability-and-logging.md)
