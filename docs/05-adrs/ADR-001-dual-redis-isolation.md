# ADR-001 — Dual Redis Isolation

## Status

Accepted.

## Context

WHSender uses Redis for two very different jobs:

1. **Task queues and results** for asynchronous workers and schedulers. Losing
   a queued task silently is unacceptable.
2. **Caches, WebSocket channel layers, short-lived locks, deduplication keys,
   pacing state, and log pub/sub.** Losing a cache entry is recoverable; the
   cache should be allowed to evict when memory is tight.

Running both on one instance creates a conflict:

- If eviction is enabled, queued work can be evicted under memory pressure.
- If eviction is disabled, cache growth can exhaust memory and take down task
  dispatch.
- Cache-heavy services can cause latency spikes for queue coordination, and
  queue backlog can interfere with real-time channel layers.
- Operational actions (for example, clearing a cache namespace) risk touching
  broker state.

## Decision

Run **two independent Redis instances**:

1. **Broker Redis Instance** — task broker and result backend only, configured
   with no eviction, used by all workers and schedulers.
2. **Cache & Pub/Sub Redis Instance** — service caches, WebSocket channel
   layers, log streaming, locks, dedupe markers, and campaign pacing state,
   configured with an eviction policy suitable for disposable data.

Within the cache instance, services use isolated logical namespaces/slots so
one domain's cache flush cannot affect another domain's coordination keys.

## Consequences

### Positive

- Queued tasks are not subject to cache eviction.
- Cache memory pressure evicts cache entries as intended.
- Broker and cache can be sized, monitored, backed up, and restarted
  independently.
- Blast radius of a cache instance failure is degraded performance/lost
  transients, not lost queues.
- Service caches have an explicit place to live without polluting broker
  coordination.

### Negative

- Two Redis instances to provision, monitor, and persist.
- Two connection configurations and memory budgets.
- Operators must know which data belongs in which instance; documentation and
  code review are required to prevent drift.
- A cache outage can cause latency spikes and rebuild storms in services that
  rely on read-through caching.

## Trade-offs and alternatives

| Alternative | Why not chosen |
|---|---|
| Single Redis with logical databases | Logical DBs share one memory/eviction policy and one failure domain; clearing one DB is operationally coupled to broker state |
| One Redis per service | Maximum isolation but excessive operational overhead and memory duplication |
| Managed queue service plus managed cache | Strong option at larger scale, but adds cost/provider coupling for current deployment |

## Invariants

1. Never store durable business truth only in either Redis instance.
2. Never enable eviction on the broker instance.
3. Never use the broker instance for general caching.
4. Lock/dedupe/pacing keys in the cache instance must carry explicit TTLs.

## Related reading

- [Data & Caching](../01-architecture/data-and-caching.md)
- [Queues & Celery Topology](../04-operations/queues-and-celery-topology.md)
- [ADR-004 — Isolated Meta Webhook Queue](ADR-004-isolated-meta-webhook-queue.md)
