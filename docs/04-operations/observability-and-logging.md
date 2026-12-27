# Observability & Logging

> Conceptual observability architecture. Exact table/field names, container
> names, Redis database indexes, route paths, and retention windows are
> intentionally omitted.

## 1. Three observability planes

WHSender separates observability into three planes so that log volume, operator
streaming, and worker health do not interfere with each other or with the
business transaction path.

| Plane | Producer | Transport / storage | Consumer |
|---|---|---|---|
| **Gateway request audit** | Identity & API Gateway request middleware | Dedicated audit log store + WebSocket channel broadcast | System-log console, operators, error triage |
| **Forwarded service logs** | Outbound, extension, media/file, and Meta services | Cache Redis pub/sub stream → log receiver → WebSocket broadcast | System-log console, external log stream consumers |
| **Health & worker reports** | Service health aggregator and worker health monitor | Aggregated in memory + signed reports stored in audit log store + WebSocket broadcast | Operator dashboard, alert channel |

Business data is not stored in the log plane, and log writes never replace or
roll back business transactions.

## 2. Gateway request audit

Every request through the Identity & API Gateway gets an audit entry recorded
in a `finally` path:

- request identifier and correlation identifier,
- route family/capability (not raw sensitive query strings),
- HTTP method and status code,
- duration,
- actor/tenant summary,
- response classification (success/client error/server error),
- error flag and optional error event reference,
- timestamp.

Errors are recorded as separate error events linked to the request record so
operators can triage, resolve, resolve-all, or delete error rows without losing
the request history.

### 2.1 Dedicated storage

Audit records live in an embedded relational file store owned by the gateway
logging domain. A database router directs logging models to that store and
prevents other domains from writing to it. This isolation:

- keeps high-volume audit writes off the core relational cluster,
- makes log retention/cleanup independent,
- reduces blast radius of log-store corruption.

See [ADR-006](../05-adrs/ADR-006-sqlite-log-router-separation.md).

## 3. Forwarded service log stream

Services that run outside the gateway process do not write directly to the
gateway audit store. Instead they publish structured log records to a
cache-Redis pub/sub stream.

```mermaid
sequenceDiagram
    autonumber
    participant S as Domain Service
    participant Pub as Cache Redis Pub/Sub
    participant LR as Log Receiver
    participant CH as WebSocket Channel Layer
    participant UI as Operator Log Console

    S->>S: Handle request / task
    S-)Pub: Publish structured log record
    Pub--)LR: Deliver record to subscriber
    LR->>LR: Normalize + classify + attach routing metadata
    LR->>CH: Broadcast to log groups
    CH--)UI: Stream log/error events
    UI->>UI: Filter, inspect, resolve, retry
```

### 3.1 Record shape (conceptual)

| Field | Purpose |
|---|---|
| `service` | Emitting service identifier |
| `level` | Debug/info/warning/error |
| `event` | Stable event key (for example, `request.failed`) |
| `tenant_ref` / `actor_ref` | Scope for filtering (sanitized) |
| `request_ref` / `task_ref` | Correlation with gateway/audit records |
| `status` / `duration_ms` | Request/task outcome and latency |
| `error_class` / `message` | Sanitized error classification, never secrets |
| `timestamp` | UTC emission time |

### 3.2 Streaming guarantees

- Delivery is best-effort and real-time; durable business/audit records live in
  their stores.
- The receiver tolerates reconnects and resubscribes.
- Log consumers can select streams for all services or a single service.
- Sensitive headers, tokens, passwords, and full PII payloads are never
  published.

## 4. System-log console

The gateway logging domain exposes an operator-only console (superuser policy)
with:

- live WebSocket streams for gateway logs, errors, service reports, internal
  logs, and forwarded external-service streams,
- REST-style queries for logs, errors, stats, service reports, and internal
  service logs/errors,
- error resolution actions (single and bulk),
- retry of a failed request where a safe replay contract exists,
- deletion of resolved/aged error rows,
- worker health report view and aggregated service-health view.

### 4.1 Live updates

The log console subscribes to channel groups. When an operator resolves an
error, the action is broadcast so other open consoles update without refresh.
Health batches are pushed to the same console so service/worker status is
visible next to logs.

## 5. Health aggregation

### 5.1 Per-service health

Every service exposes a lightweight health/readiness endpoint returning:

- service name/role,
- liveness/readiness status,
- dependency summary where safe (database/cache/broker reachable),
- version/build metadata (optional).

Public/edge routing may reach health endpoints without user authentication, but
health payloads must not expose credentials or internal addresses.

### 5.2 Aggregated health

The gateway can poll or receive service health summaries and present:

- per-service up/down/degraded status,
- last check time,
- recent worker-health report summary.

An auxiliary health checker can poll endpoints and publish snapshots to the
cache Redis pub/sub channel; the log receiver forwards them to the console.
This auxiliary checker is optional tooling, not a hard runtime dependency.

## 6. Worker health monitor

The worker health monitor is described in detail in
[Queues & Celery Topology](queues-and-celery-topology.md). From an
observability standpoint it:

- runs as a separate process so it survives application failures,
- probes broker reachability and worker/beat liveness,
- emits a signed report to the gateway logging domain,
- triggers operator alerting on unhealthy states.

The alerting integration is deployment-specific; no provider credentials,
tokens, or bot identifiers are part of this showcase.

## 7. Log hygiene and redaction

| Data class | Handling |
|---|---|
| Credentials (API keys, tokens, passwords, signing secrets) | Never logged |
| Full request/response bodies | Not logged by default; bounded previews only where required and sanitized |
| Phone numbers / customer identities | Minimized or hashed in diagnostics/exports |
| Stack traces | Stored for operators where useful; never returned to clients |
| Debug event payloads | Bounded retention, sanitized previews, access-controlled export |
| Audit/error rows | Retention/cleanup policy owned by logging domain |

## 8. Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Audit store write fails | Request still succeeds; audit gap | Local fallback logging; alert on sustained failures |
| Cache Redis log stream unavailable | Forwarded logs lost in real time | Services buffer briefly or drop; durable audit remains for gateway requests |
| Log receiver down | Stream backlog/subscriber loss | Receiver auto-restarts and resubscribes; logs are best-effort |
| WebSocket disconnect | Console misses live updates | Reconnect and backfill via query API |
| Health endpoint slow | Aggregated health degrades | Short per-service timeout; report stale/degraded rather than hanging |
| Worker health monitor down | No fresh worker report | Container auto-restart; gateway shows stale report timestamp |

## 9. Related reading

- [Gateway Request Lifecycle](../02-flows/gateway-request-lifecycle.md)
- [Queues & Celery Topology](queues-and-celery-topology.md)
- [ADR-006 — SQLite Log Router Separation](../05-adrs/ADR-006-sqlite-log-router-separation.md)
- [Backup, Restore & Retention](backup-restore-and-retention.md)
