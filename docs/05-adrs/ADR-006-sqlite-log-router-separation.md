# ADR-006 — SQLite Log Router Separation

## Status

Accepted.

## Context

The gateway records request/error audit data at high volume:

- every client request can produce a request record,
- failures produce linked error records,
- internal services stream additional logs/errors,
- operators resolve/delete error rows and query statistics,
- health/worker reports are stored alongside audit data.

Writing this data into the core business database would create several
problems:

- audit writes could contend with account/campaign transactions,
- log retention/cleanup would touch the business database and its backups,
- a burst of errors could pressure the core cluster,
- logging failures could tempt transactional coupling with business requests.

## Decision

Store gateway audit and error data in a **dedicated embedded relational file
store** (SQLite) owned by the gateway logging domain:

1. A **database router** directs only logging-domain models to the dedicated log
   store; all other apps are rejected from migrating to it.
2. Audit writes happen on a **side channel** (request middleware `finally`
   path), never inside the business transaction.
3. Log data is exposed to operators through the logging domain APIs and
   WebSocket streams, not through ad-hoc queries from other domains.
4. Forwarded service logs arrive via Redis pub/sub and are re-broadcast; they
   do not force synchronous cross-service writes into the log store.
5. The dedicated log store is included as an independent backup/restore target.

## Consequences

### Positive

- Core relational cluster is insulated from request/error log volume.
- Log cleanup, retention, and backup are independent of business data.
- Logging failure does not roll back or block user requests.
- Local file store is simple to operate and cheap for moderate write volume.
- Audit data is colocated with its consumers (gateway logging domain).

### Negative

- Embedded SQLite has limited concurrent-write throughput compared with a
  client-server database; very high write rates or multiple replicas would
  require revisiting.
- Cross-domain reporting joins between business data and logs require
  application-level assembly rather than SQL joins.
- Log store backup/restore is a separate target that must be included in
  disaster recovery procedures.
- Multiple gateway replicas each having a local SQLite file would fragment log
  data unless routed to a shared logging instance or replaced by a centralized
  store.

## Trade-offs and alternatives

| Alternative | Why not chosen |
|---|---|
| Store logs in the core business database | Couples log volume/retention to core transactions and backups |
| Direct synchronous writes to a central log service | Adds a runtime dependency to every request; failure would risk request path |
| External search/log platform | Attractive at larger scale, but adds infrastructure/ops cost for current requirements |
| Per-service log files only | Poor queryability and no operator console |

## Revisit triggers

Move to a dedicated log database or managed log/search platform when:

- sustained audit/error write rate approaches embedded-store limits,
- multiple gateway replicas need a shared log query surface,
- retention/search requirements exceed simple filtering and full-text needs,
- operators need long-range analytics across business and audit data.

## Related reading

- [Data & Caching](../01-architecture/data-and-caching.md)
- [Observability & Logging](../04-operations/observability-and-logging.md)
- [Backup, Restore & Retention](../04-operations/backup-restore-and-retention.md)
- [Gateway Request Lifecycle](../02-flows/gateway-request-lifecycle.md)
