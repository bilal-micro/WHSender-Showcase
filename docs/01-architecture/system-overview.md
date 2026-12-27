# System Overview

> Conceptual architecture view for the WHSender public showcase. Exact ports,
> network names, hostnames, credentials, and internal identifiers are omitted.

## 1. Architectural style

WHSender is a multi-tenant messaging and automation platform composed of a
small fleet of focused services behind an identity-aware API gateway. Most
business capabilities are independent Django/DRF services; one session-heavy
WhatsApp capability is implemented as a Go service, and the browser surface is
a set of React single-page applications.

The design favors:

- **A single edge trust boundary** — clients reach domain services through the
  Identity & API Gateway, which authenticates, authorizes, and injects scoped
  identity context.
- **Private networking by default** — databases, caches, workers, and internal
  APIs live on a private service network; only edge-facing proxies are exposed
  to the client network.
- **Asynchronous work for anything bursty** — campaign dispatch, webhook
  processing, retries, retention, and periodic automation run on isolated task
  queues.
- **Explicit state ownership** — each service owns its persistence domain and
  calls other services through signed internal contracts rather than sharing
  tables.

## 2. Logical layers

```mermaid
flowchart TB
    subgraph Clients["Client Layer"]
        UI["React / mobile web apps"]
        API["External API consumers"]
    end

    subgraph Edge["Edge Layer"]
        Proxy["Edge Proxy<br/>TLS termination • routing"]
    end

    subgraph GatewayLayer["Gateway Layer"]
        Gateway["Identity & API Gateway<br/>Authentication • authorization • context injection"]
    end

    subgraph Services["Core Domain Services"]
        Outbound["Outbound API Service"]
        Extension["Extension Dispatch Service"]
        MetaSvc["Meta Cloud Service"]
        Chatbot["Chatbot & Live-Inbox Service"]
        Files["Media & File Service"]
        Bridge["Go Session Bridge Service"]
    end

    subgraph Async["Async Execution"]
        Workers["Dedicated Worker Pools"]
        Schedulers["Periodic Schedulers"]
    end

    subgraph Data["Data & Messaging"]
        CoreDB[("Core Relational Cluster")]
        ChatDB[("Dedicated Chatbot DB")]
        BrokerRedis[("Broker Redis")]
        CacheRedis[("Cache & Pub/Sub Redis")]
        SessionStore[("Session & Media Volumes")]
    end

    UI --> Proxy
    API --> Proxy
    Proxy --> Gateway
    Gateway --> Outbound
    Gateway --> Extension
    Gateway --> MetaSvc
    Gateway --> Chatbot
    Gateway --> Files
    Gateway --> Bridge
    Outbound --> Bridge
    Extension --> Bridge
    Chatbot --> Bridge
    MetaSvc --> Chatbot
    Outbound --> Workers
    Extension --> Workers
    Chatbot --> Workers
    MetaSvc --> Workers
    Workers --> Schedulers
    Outbound --> CoreDB
    Extension --> CoreDB
    MetaSvc --> CoreDB
    Gateway --> CoreDB
    Chatbot --> ChatDB
    Outbound --> CacheRedis
    Chatbot --> CacheRedis
    MetaSvc --> CacheRedis
    Workers --> BrokerRedis
    Bridge --> SessionStore
    Files --> SessionStore
```

## 3. Network segmentation

| Zone | Members | Exposure | Purpose |
|---|---|---|---|
| **Edge Proxy Network** | Edge proxy and edge-facing HTTP/WebSocket entrypoints | Reachable by the external reverse proxy | Accepts browser and API traffic and routes by host/path |
| **Private Service Network** | Domain services, workers, schedulers, databases, Redis instances, gateway, session bridge | Internal only | Service-to-service calls, task execution, persistence |
| **Data plane** | Core Relational Cluster, Dedicated Chatbot DB, transaction poolers, both Redis instances, volumes | Private only | Durable state, queues, caches, streaming, file/session storage |

Only the edge proxy is intended to receive untrusted client traffic. Services
should not assume the private network replaces authentication: every
service-to-service call carrying privileged actions must be signed and scoped.

## 4. Service catalog

| Capability | Runtime style | Primary responsibility | Trust boundary |
|---|---|---|---|
| **Identity & API Gateway** | Django + DRF + Channels | Workspace/account management, roles, subscriptions, edge authentication, request forwarding, audit capture, backup control | Public edge + signed internal endpoints |
| **Outbound API Service** | Django + DRF + Channels | API-driven campaign sends, process controls, send logs, dispatch workflows | Trusts gateway context; signs calls to other services |
| **Extension Dispatch Service** | Django + DRF + Channels | Extension-style campaign creation, process lifecycle, retries and cancellation | Trusts gateway context; signs calls to other services |
| **Meta Cloud Service** | Django + DRF + Channels | Template management, Meta bulk campaigns, Embedded Signup onboarding, webhook ingestion and retries | Trusts gateway context; verifies Meta webhook signatures; signs internal calls |
| **Chatbot & Live-Inbox Service** | Django + DRF + Channels | Visual flow engine, customer sessions, staff inbox, rooms/tickets, real-time updates | Trusts gateway context; signed webhook intake |
| **Media & File Service** | Django + DRF | Upload validation, media serving, backup export, retention purge | Signed internal access or gateway-issued identity with company match |
| **Go Session Bridge Service** | Go | WhatsApp session lifecycle, QR pairing, send/media bridging, inbound event forwarding | Signed internal callers only; health endpoint is public |
| **Worker Pools** | Task workers | Campaign delivery, webhook forwarding, retries, health checks, cleanup | Private network only submitters |
| **Periodic Schedulers** | Scheduler instances | Scheduled campaigns, retries, ticket/room lifecycle, backups, retention | Private network only |

## 5. Shared infrastructure

- **Core Relational Cluster** — hosts the gateway database and the logical
  databases of the outbound, extension, and Meta services. Accessed through a
  transaction-mode connection pooler for runtime traffic; schema migrations
  bypass the pooler.
- **Dedicated Chatbot DB** — isolated relational cluster for the chatbot and
  inbox domain, with its own transaction-mode pooler.
- **Broker Redis Instance** — task broker and result backend only, configured
  without eviction.
- **Cache & Pub/Sub Redis Instance** — per-service read-through caches,
  WebSocket channel layers, short-lived locks, webhook deduplication, campaign
  pacing state, and log streaming, configured with an eviction policy suitable
  for disposable data.
- **Volumes** — uploaded media, session state, backup archives, and persistent
  database storage.

## 6. Architectural invariants

1. Browser and external API traffic enters through the Identity & API Gateway;
   public edge routes are an explicit allow-list.
2. Downstream services trust identity context only when it was injected by the
   gateway or supplied by a signed internal caller.
3. Cross-service privileged operations require a timestamped, fail-closed
   signature; unsigned calls are rejected.
4. Each service owns its data. Cross-domain reads use signed internal endpoints
   or asynchronous propagation.
5. Live user-facing work (webhooks, inbox events) must not be starved by bulk
   campaigns or retry backlogs.
6. Logs are stored separately from business data and are streamed to a
   dedicated console rather than written synchronously to the primary database.

## 7. Related reading

- [Data & Caching](data-and-caching.md)
- [Security Model](security-model.md)
- [Gateway Request Lifecycle](../02-flows/gateway-request-lifecycle.md)
- [ADR Index](../05-adrs/README.md)
