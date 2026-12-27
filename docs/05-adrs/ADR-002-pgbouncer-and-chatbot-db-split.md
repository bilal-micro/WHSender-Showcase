# ADR-002 — Pooling & Chatbot DB Split

## Status

Accepted.

## Context

The platform has two distinct relational workloads:

1. **Transactional account, campaign, and webhook metadata** accessed by the
   gateway and domain APIs, with bursty Celery workers and strict availability
   needs for login and routing.
2. **Chatbot and live-inbox state** with flow-tree traversal, message rows,
   room/ticket lists, periodic flow evaluation, and real-time staff dashboards.

Sharing one cluster and a naive per-process connection model would cause:

- database connection exhaustion under worker/web concurrency,
- inbox queries and flow updates competing with authentication and campaign
  metadata,
- schema migrations and high-volume writes contending in one instance,
- unpredictable latency during campaign bursts.

## Decision

1. **Separate the chatbot workload into its own PostgreSQL cluster**
   (Dedicated Chatbot DB), owned exclusively by the Chatbot & Live-Inbox
   Service and its workers.
2. **Use transaction-mode connection poolers** in front of the relational
   clusters for runtime traffic from the gateway and chatbot services.
3. **Schema migrations bypass the poolers** and connect directly to the owning
   cluster.
4. Keep the core domains in logical databases on the Core Relational Cluster,
   still using a pooler for the gateway runtime path.

## Consequences

### Positive

- Stable database connection counts regardless of worker concurrency.
- Chatbot/inbox load cannot starve authentication or campaign metadata.
- Each cluster can be sized, backed up, restored, and tuned independently.
- Schema lifecycle of the chatbot domain is isolated.
- Pooler becomes the single control point for runtime connection limits.

### Negative

- Two clusters plus poolers increase infrastructure footprint and operational
  surface.
- Transaction-mode pooling forbids session-level assumptions; services must
  avoid session-scoped state and keep connection health checks enabled.
- Migrations require a direct connection path and must not be accidentally run
  through the pooler.
- Every new server-side dependency must be deployed/configured for every
  environment.

## Trade-offs and alternatives

| Alternative | Why not chosen |
|---|---|
| Single cluster for all domains | Simpler operations but couples inbox bursts to gateway availability and requires larger vertical scaling |
| Application-level connection limiting without pooler | Harder to enforce consistently across Django processes and workers; connection churn remains |
| Session-mode pooling | More compatible with session features but limits multiplexing benefits and increases server connection count |
| Database-per-service with separate clusters for every service | Strong isolation but too many clusters for the current team/scale |

## Operational rules

1. Runtime traffic uses the pooler; DDL/migrations use the direct cluster
   endpoint.
2. Never enable long-lived session state assumptions in pooled connections.
3. Monitor pooler wait time and server connection saturation, not just database
   CPU.
4. Backups dump logical databases from the owning cluster, not through the
   pooler.
5. Add a new logical database through idempotent deployment initialization
   before the owning service starts.

## Related reading

- [Data & Caching](../01-architecture/data-and-caching.md)
- [System Overview](../01-architecture/system-overview.md)
- [Backup, Restore & Retention](../04-operations/backup-restore-and-retention.md)
