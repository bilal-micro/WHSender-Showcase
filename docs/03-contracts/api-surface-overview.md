# API Surface Overview

> Conceptual capability map only. Concrete internal paths, route prefixes,
> header names, service hostnames, and port numbers are intentionally omitted.

## 1. Access model

All non-public capabilities are reached through the Identity & API Gateway:

```text
Client
  └─ HTTPS (edge proxy)
       └─ Identity & API Gateway
            ├─ authenticate credential
            ├─ authorize role + subscription
            ├─ inject tenant/identity context
            └─ forward to capability owner
```

Public capabilities are limited to:

- liveness/readiness checks,
- selected file retrieval and customer callback endpoints,
- selected edge webhook endpoints,
- aggregated service-health views.

Everything else requires a valid session/JWT or a prefixed API key scoped to a
company.

## 2. Capability families

| Capability family | Owner | Conceptual operations | Typical caller |
|---|---|---|---|
| **Identity & workspace** | Identity & API Gateway | Sign up/in, account lookup, staff/company/department CRUD, role and permission management, password change, subscription checks | Panel UI, internal services |
| **API credential lifecycle** | Identity & API Gateway | Create/list/revoke prefixed API keys, inspect key metadata | Company managers |
| **Gateway forwarding** | Identity & API Gateway | Authenticated forwarding to a capability owner; public allow-listed forwarding | All clients |
| **Outbound API campaign** | Outbound API Service | Create send request, upload attachment, inspect logs/process state, pause/resume/cancel, repeat/cancel by process | Integrators, API portal |
| **Extension campaign** | Extension Dispatch Service | Create extension send process, list/repeat/cancel processes, inspect logs, pause/resume/cancel | Extension client |
| **Meta templates** | Meta Cloud Service | List/fetch templates, check template status, create/delete templates, upload template media | Panel UI |
| **Meta messaging & bulk** | Meta Cloud Service | Send template message, create bulk campaign, pause/resume/cancel, inspect process status, fetch analytics/company reports, generate/download report files | Panel UI |
| **Meta connection console** | Meta Cloud Service | Configure connection, start Embedded Signup, import/refresh/retry/remove/disconnect, request/verify phone OTP, trigger coexistence sync, inspect debug events/webhooks, resolve retries, sanitized diagnostic export, redacted Graph read proxy | Company managers |
| **Meta webhooks** | Meta Cloud Service | Verify challenge; ingest webhook events; process live events asynchronously; recover retryable failures | Meta Cloud, edge proxy |
| **Chatbot flow builder** | Chatbot & Live-Inbox Service | Save/load/delete flow trees, fetch active tree and tree data, AI helper for flow authoring, inbound message intake | Panel UI, channel gateways |
| **Live inbox** | Chatbot & Live-Inbox Service | List/search rooms, open/close/takeover/transfer conversations, send messages, quick replies, pin/name/notes, ratings, staff statistics, manager dashboards | Staff panel, mobile inbox |
| **Chatbot diagnostics** | Chatbot & Live-Inbox Service | Room message history, flow/chat logs, API logs, ticket reports, staff message reports, message counters | Staff/managers |
| **Media & files** | Media & File Service | Upload file, list files, fetch file by identifier, backup export/restore, retention purge | Internal services, panel UI |
| **WhatsApp session controls** | Go Session Bridge Service | Connect/pair, QR lookup, status lookup, disconnect, rebuild, send text/media | Gateway (panel actions), outbound/extension/chatbot services |
| **System logs** | Identity & API Gateway logging domain | Query logs/errors/stats/reports, resolve errors, retry failed requests, view Celery/service health, stream logs over WebSocket | Superuser operators |
| **Backup & restore** | Identity & API Gateway backup domain | Create backup, restore from backup, schedule backups, manage retention policy and history | Superuser operators |
| **Health & readiness** | All services | Per-service health endpoint; gateway health aggregation | Edge proxy, operators |

## 3. Routing semantics

- The gateway derives the target capability from the request family and
  resolves the active service endpoint from cached configuration.
- Domain services never expose their internal network address to clients.
- A route family that is not recognized is rejected before any forwarding.
- Public routes are an allow-list; adding a public route requires an explicit
  security review.

## 4. Credential and context rules

| Caller type | Credential | Scope source |
|---|---|---|
| Panel UI | Session/JWT | Gateway account/company record |
| External API consumer | Prefixed API key or JWT | Key owner/account and company |
| Internal service | Signed service request | Caller allow-list + signed payload context |
| Webhook provider | Provider signature plus public/edge route policy | Resolved phone/WABA → account mapping |
| File fetch (public path) | Signed fragment/key or gateway identity | File record ownership and expiry |

Domain services must use the gateway-injected company/tenant context and must
reject requests that lack it on tenant-scoped capabilities.

## 5. Illustrative request/response conventions

### 5.1 Success envelope

Most JSON APIs return domain-specific objects directly or under a small
envelope. Example (illustrative):

```json
{
  "ok": true,
  "data": {
    "process_ref": "proc_demo_0142",
    "status": "accepted",
    "recipient_count": 3
  },
  "request_ref": "req_demo_9f3a"
}
```

### 5.2 Error envelope

Errors are normalized to avoid leaking stack traces or internal addresses:

```json
{
  "ok": false,
  "error": {
    "code": "service_unavailable",
    "message": "The target capability is temporarily unavailable.",
    "request_ref": "req_demo_9f3a"
  }
}
```

| HTTP status | Meaning | Typical cause |
|---|---|---|
| 400 | Bad request | Malformed payload or unsupported option |
| 401 | Unauthenticated | Missing/invalid/expired credential |
| 403 | Forbidden | Role, subscription, or tenant scope failure |
| 404 | Not found | Capability or resource does not exist in tenant scope |
| 409 | Conflict | Duplicate process/onboarding transition |
| 422 | Unprocessable | Semantically invalid campaign/flow definition |
| 429 | Rate limited | Edge/gateway/capability throttle |
| 503 | Service unavailable | Downstream dependency unavailable |

### 5.3 Pagination and filtering

List endpoints conceptually support:

- cursor or page/limit pagination,
- time-range and status filters,
- tenant-scoped search,
- stable ordering for log/inbox/campaign views.

Exact query parameter names are intentionally not published.

## 6. WebSocket surfaces

| Surface | Owner | Purpose | Auth |
|---|---|---|---|
| **Staff inbox socket** | Chatbot & Live-Inbox Service | Real-time room/message updates, staff actions, duplicate-session eviction | Token verified; identity resolved to company/role |
| **Flow assistant socket** | Chatbot & Live-Inbox Service | Flow-builder AI helper | Token + account scope |
| **System log socket** | Identity & API Gateway | Operator log/error/health live stream | Superuser/session policy |
| **External log stream socket** | Identity & API Gateway logging domain | Stream forwarded service logs to operators | Superuser/session policy |
| **Legacy session state socket** | Outbound/Extension services | Legacy client state push (send path removed) | Token |

## 7. Versioning and compatibility

- Public examples use placeholder hosts (`api.example.com`,
  `app.example.com`) and placeholder identifiers (`company_demo`,
  `tok_example_...`).
- Capability changes should preserve backward compatibility for at least one
  release; additive fields are preferred over renames.
- Internal contracts are versioned by rollout order, not by exposing internal
  paths publicly.

## 8. Related reading

- [Gateway Headers & HMAC](gateway-headers-and-hmac.md)
- [Event & Webhook Schemas](event-and-webhook-schemas.md)
- [Gateway Request Lifecycle](../02-flows/gateway-request-lifecycle.md)
- [Security Model](../01-architecture/security-model.md)
