# Gateway Request Lifecycle

> Conceptual end-to-end trace of a browser or API request through the
> Identity & API Gateway. Internal route prefixes, exact header names, and
> concrete timeout values are intentionally omitted.

## 1. Purpose

Every client request that is not explicitly public is authenticated and
authorized once at the gateway, then forwarded to the owning domain service
with a scoped identity/tenant context. The gateway also records an audit entry
on a side channel so logging cannot block or roll back the business call.

## 2. Happy path and failure branches

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant E as Edge Proxy
    participant G as Identity & API Gateway
    participant CR as Cache Redis
    participant S as Domain Service
    participant L as Audit Log Store
    participant WS as Log Streamer

    C->>E: HTTPS request
    E->>G: Route by host/path

    G->>G: Classify public allow-list vs authenticated route

    alt Public allow-listed route
        G->>G: Apply public-route guard
    else Authenticated route
        G->>G: Resolve credential (prefixed API key or bearer JWT)
        alt Missing or invalid credential
            G-->>C: Authentication error
        else Credential valid
            G->>G: Load account/role and verify subscription
            alt Subscription inactive or forbidden
                G-->>C: Authorization error
            else Allowed
                G->>CR: Resolve active service endpoint
                alt Cache miss
                    CR-->>G: Miss
                    G->>G: Use configured fallback endpoint
                else Cache hit
                    CR-->>G: Service endpoint
                end
                G->>G: Build injected identity/tenant context
                G->>S: Forward method, path, body, files, context
                alt Downstream unreachable or 5xx
                    S-->>G: Timeout or upstream error
                    G-->>C: Normalized service-unavailable response
                else Downstream responds
                    S-->>G: JSON / redirect / binary response
                    G-->>C: Passthrough with normalized errors
                end
            end
        end
    end

    G-)L: Persist request/error audit metadata
    L-)WS: Broadcast audit and error events
```

## 3. Step-by-step behavior

### 3.1 Edge routing

The edge proxy terminates TLS and routes by hostname/path to the Identity & API
Gateway. Static single-page applications are served separately; API and
WebSocket traffic share the same gateway boundary.

### 3.2 Route classification

The gateway checks whether the path is an explicit public route:

- health and readiness checks,
- selected file-fetch or customer callback endpoints,
- selected outbound/edge webhooks,
- aggregated service health views.

If the path is not public, authentication is mandatory.

### 3.3 Credential resolution

Supported credentials:

- **Prefixed API key** — the gateway identifies the key record by its public
  prefix, hashes the presented secret, and compares in constant time. Inactive
  or expired keys are rejected.
- **Bearer JWT** — signature and claims are verified; the subject is resolved
  to an active account. Role and superuser requirements are checked against
  the route family.

Credential resolution failures return an authentication error without
forwarding.

### 3.4 Subscription and role checks

For authenticated routes the gateway verifies that the account is active, has
an unexpired subscription in a supported package, and is permitted to access
the requested capability. Role-gated capabilities (for example, staff
management, billing configuration, system logs) require the corresponding role
or superuser flag.

### 3.5 Service resolution

The first route segment identifies the target capability. The gateway resolves
its active endpoint from a cache of service configuration records, falling back
to configured defaults if the cache is cold. Unknown capabilities are rejected
before any network call.

### 3.6 Context injection and forwarding

Before forwarding, the gateway constructs a clean upstream request:

1. Strip client-supplied trusted headers.
2. Inject the resolved identity, tenant/company, role, department, subscription,
   and channel binding context.
3. Preserve request method, query string, body, and multipart files.
4. Call the resolved domain service over the private network.

Domain services treat the injected context as authoritative and scope every
query by tenant.

### 3.7 Response normalization

Downstream responses are classified:

- JSON responses pass through with status preserved where appropriate.
- Redirects pass through.
- Upstream 5xx errors are rewritten to a stable service-unavailable payload so
  stack traces and internal addresses never reach the client.
- Binary/file responses stream through without JSON wrapping.

## 4. Audit logging side channel

Logging runs independently of the business response path:

- The gateway middleware records method, route family, status, duration,
  identity/tenant summary, and error flags in the dedicated audit log store.
- The audit record is written in a `finally` path so both successes and
  failures are captured.
- Events relevant to operators are broadcast over a WebSocket log channel.
- Domain services that run outside the gateway process publish log records to
  the cache Redis log stream. A dedicated log receiver subscribes, normalizes,
  and re-broadcasts them to the system-log console.

Failure to write an audit entry is isolated from the user request and does not
change the business outcome.

## 5. WebSocket upgrade path

Real-time staff inbox and log-console sockets are terminated at the edge and
routed to the owning service. The gateway/service verifies the token, resolves
the account/company identity, subscribes the socket to the relevant groups, and
disconnects duplicate sessions for the same staff identity when policy
requires a single active connection.

## 6. Failure and security matrix

| Scenario | Gateway action | Client outcome |
|---|---|---|
| No credential on private route | Stop before forwarding | Authentication error |
| Malformed/expired API key | Stop; optionally audit failure | Authentication error |
| Invalid JWT signature | Stop | Authentication error |
| Inactive/expired subscription | Stop | Authorization error |
| Unauthorized role | Stop | Forbidden |
| Unknown target capability | Stop | Not found |
| Service config cache miss | Use fallback endpoint if configured | Normal response or normalized error |
| Downstream timeout | Normalize error; audit duration/status | Service unavailable |
| Downstream 5xx with internal detail | Rewrite body | Generic service unavailable |
| Audit-store failure | Log locally; do not fail request | Original response |

## 7. Operational notes

- The gateway should be horizontally scalable; it keeps no request-scoped state
  beyond credentials and forwarded context.
- Cached service endpoints use explicit invalidation when configuration
  changes.
- Health aggregation is itself a public/controlled route; it polls service
  health endpoints and summarizes availability without exposing internal
  addresses.
- Rate limiting, request-size limits, and connection limits belong at the edge
  proxy and are configured per deployment.

## 8. Related reading

- [Security Model](../01-architecture/security-model.md)
- [Gateway Headers & HMAC](../03-contracts/gateway-headers-and-hmac.md)
- [API Surface Overview](../03-contracts/api-surface-overview.md)
- [Observability & Logging](../04-operations/observability-and-logging.md)
