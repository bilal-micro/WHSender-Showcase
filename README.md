# WHSender — Public Architecture & Documentation Showcase

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-Showcase-4F46E5?style=for-the-badge" alt="Architecture Showcase" height="28">
  <img src="https://img.shields.io/badge/Django-DRF-092E20?style=for-the-badge&amp;logo=django&amp;logoColor=white" alt="Django REST Framework" height="28">
  <img src="https://img.shields.io/badge/Go-Session_Bridge-00ADD8?style=for-the-badge&amp;logo=go&amp;logoColor=white" alt="Go Session Bridge" height="28">
  <img src="https://img.shields.io/badge/PostgreSQL-Pooled-4169E1?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" height="28">
  <img src="https://img.shields.io/badge/Redis-Broker_%26_Cache-DC382D?style=for-the-badge&amp;logo=redis&amp;logoColor=white" alt="Redis Broker and Cache" height="28">
  <img src="https://img.shields.io/badge/License-Proprietary-475569?style=for-the-badge" alt="Proprietary License" height="28">
</p>

**Public Architecture & Documentation Showcase — Proprietary source code is hosted privately.**

WHSender is a multi-tenant WhatsApp messaging, automation, and live-support
platform built as a containerized microservice fleet. This repository presents
the system architecture, runtime flows, interface contracts, operational
patterns, and architectural decision records at a conceptual level — without
shipping application source code or production secrets.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="showcase/demo-dark.svg" type="image/svg+xml" />
  <source media="(prefers-color-scheme: light)" srcset="showcase/demo-light.svg" type="image/svg+xml" />
  <img src="showcase/demo-light.svg" alt="WHSender architecture showcase: clients, edge proxy, identity and API gateway, core services, session bridge, and data stores" width="100%" />
</picture>

## What the platform does

- **Multi-tenant workspace management** with companies, departments, staff roles, subscription packages, and scoped API credentials.
- **Dual-channel WhatsApp delivery** via the Meta Cloud API and a Go Session Bridge Service for non-Meta sessions.
- **Campaign dispatch** with queue isolation, pacing controls, pause/resume/cancel, and adaptive cooldowns.
- **Visual chatbot flow engine** with message, condition, API, data-table, periodic, and event nodes.
- **Live-support inbox** with staff takeover, transfers, quick replies, ratings, and real-time WebSocket updates.
- **Operational tooling** for health aggregation, decoupled log streaming, scheduled backups, retention, and recovery.

## High-level topology

```mermaid
flowchart LR
    Clients["Clients<br/>Web apps • API consumers"] --> Edge["Edge Proxy"]
    Edge --> Gateway["Identity & API Gateway"]
    Gateway --> Services["Core Domain Services"]
    Services --> Bridge["Go Session Bridge"]
    Services --> Meta["Meta Cloud API"]
    Services --> Broker[("Broker Redis<br/>Task broker")]
    Services --> Cache[("Cache & Pub/Sub Redis")]
    Services --> CoreDB[("Core Relational Cluster<br/>Pooled access")]
    Services --> ChatDB[("Dedicated Chatbot DB")]
    Bridge --> Meta
```

> Ports, credentials, exact network names, database indexes, and internal
> identifiers are intentionally omitted. See the documentation index below for
> the approved conceptual model.

## Documentation index

### 01 — Architecture

| Document | Focus |
|---|---|
| [System Overview](docs/01-architecture/system-overview.md) | Logical layers, network segmentation, service catalog |
| [Data & Caching](docs/01-architecture/data-and-caching.md) | Relational clusters, transaction-mode pooling, dual Redis roles, log isolation |
| [Security Model](docs/01-architecture/security-model.md) | Edge authentication, context injection, fail-closed service signing, tenant boundaries |

### 02 — Runtime Flows

| Document | Focus |
|---|---|
| [Gateway Request Lifecycle](docs/02-flows/gateway-request-lifecycle.md) | Authenticated forwarding, failure handling, asynchronous audit logging |
| [Meta Onboarding & Webhooks](docs/02-flows/meta-onboarding-and-webhooks.md) | Embedded Signup state machine, OTP/coexistence, deduplication, retries |
| [WhatsApp Go Session Lifecycle](docs/02-flows/whatsapp-go-session-lifecycle.md) | Pairing, session deduplication, health synchronization, teardown/rebuild |
| [Messaging & Chatbot Flow](docs/02-flows/messaging-and-chatbot-flow.md) | Campaign dispatch, pacing, flow engine, live inbox |

### 03 — Contracts

| Document | Focus |
|---|---|
| [API Surface Overview](docs/03-contracts/api-surface-overview.md) | Capability families and conceptual routing |
| [Gateway Headers & HMAC](docs/03-contracts/gateway-headers-and-hmac.md) | Illustrative context propagation and signing envelope |
| [Event & Webhook Schemas](docs/03-contracts/event-and-webhook-schemas.md) | Sanitized illustrative JSON payloads |

### 04 — Operations

| Document | Focus |
|---|---|
| [Queues & Celery Topology](docs/04-operations/queues-and-celery-topology.md) | Queue isolation, live-vs-bulk separation, worker health monitoring |
| [Backup, Restore & Retention](docs/04-operations/backup-restore-and-retention.md) | Graceful drain, backup destinations, retention cleanup |
| [Observability & Logging](docs/04-operations/observability-and-logging.md) | Decoupled log storage, stream delivery, WebSocket log console |

### 05 — Architecture Decision Records

| Document | Focus |
|---|---|
| [ADR Index](docs/05-adrs/README.md) | Decision summary and trade-off matrix |
| [ADR-001 — Dual Redis Isolation](docs/05-adrs/ADR-001-dual-redis-isolation.md) | Broker vs. cache/pub-sub separation |
| [ADR-002 — Pooling & Chatbot DB Split](docs/05-adrs/ADR-002-pgbouncer-and-chatbot-db-split.md) | Transaction pooling and workload isolation |
| [ADR-003 — Signed Service Trust](docs/05-adrs/ADR-003-hmac-internal-service-trust.md) | Fail-closed service-to-service authentication |
| [ADR-004 — Isolated Webhook Queue](docs/05-adrs/ADR-004-isolated-meta-webhook-queue.md) | Protecting live webhooks from bulk backlog |
| [ADR-005 — Dual Channel WhatsApp](docs/05-adrs/ADR-005-dual-channel-whatsapp-meta-and-go.md) | Meta Cloud API plus Go session bridge |
| [ADR-006 — SQLite Log Separation](docs/05-adrs/ADR-006-sqlite-log-router-separation.md) | Dedicated audit/log storage path |

## Repository hygiene

This repository is documentation-only. It contains no application source
files, no environment files, no database dumps, no Git history from the
private codebase, and no client data. All payloads and hostnames in examples
use placeholder domains and dummy values.

See [LICENSE](LICENSE) for usage terms.
