# Architecture Decision Records

Conceptual ADRs for WHSender. Each record captures the context, decision,
consequences, and trade-offs without exposing production identifiers or source
code.

| ADR | Decision | Status | Primary quality attribute |
|---|---|---|---|
| [ADR-001](ADR-001-dual-redis-isolation.md) | Separate broker Redis from cache/pub-sub Redis | Accepted | Reliability & blast-radius isolation |
| [ADR-002](ADR-002-pgbouncer-and-chatbot-db-split.md) | Transaction-mode pooling plus a dedicated chatbot database cluster | Accepted | Scalability & workload isolation |
| [ADR-003](ADR-003-hmac-internal-service-trust.md) | Timestamped HMAC service-to-service trust with fail-closed checks | Accepted | Security & integrity |
| [ADR-004](ADR-004-isolated-meta-webhook-queue.md) | Dedicated isolated queue and worker pool for live Meta webhooks | Accepted | Latency & fairness |
| [ADR-005](ADR-005-dual-channel-whatsapp-meta-and-go.md) | Support Meta Cloud API and a Go session bridge behind one normalized event contract | Accepted | Product flexibility & channel resilience |
| [ADR-006](ADR-006-sqlite-log-router-separation.md) | Store gateway audit logs in a dedicated embedded log store via a router | Accepted | Stability & operational simplicity |

## Trade-off matrix

| ADR | Main benefit | Main cost | Revisit trigger |
|---|---|---|---|
| ADR-001 | Queued work cannot be evicted by cache pressure; caches can evict freely | Two Redis instances to operate and back up | Very large queue volume or need for managed Redis clustering |
| ADR-002 | Stable connection counts; inbox load isolated from campaign/auth database | Extra poolers/cluster; DDL must bypass pooler | Multi-region database or sustained pooler saturation |
| ADR-003 | Strong tamper/replay protection for internal calls | Shared-secret rotation coordination; body buffering at verifiers | Move to workload identity/mTLS at service mesh layer |
| ADR-004 | Live webhooks stay responsive under campaign backlog | More queues/workers; retry-store complexity | Managed queue service or autoscaling worker platform |
| ADR-005 | Supports both Meta-native and non-Meta accounts with one inbox/flow engine | Two channel integrations and normalization layer | Retire bridge or add another provider |
| ADR-006 | Log volume isolated from business database; simple log backup | Embedded log store has limited concurrent-write ceiling | Move logs to dedicated search/log database at scale |

## How to read an ADR

Each ADR uses the sections:

- **Status** — Accepted / Superseded / Deprecated.
- **Context** — forces and constraints.
- **Decision** — the chosen architecture.
- **Consequences** — positive and negative outcomes.
- **Trade-offs and alternatives** — what was not chosen.

## Related reading

- [System Overview](../01-architecture/system-overview.md)
- [Data & Caching](../01-architecture/data-and-caching.md)
- [Security Model](../01-architecture/security-model.md)
