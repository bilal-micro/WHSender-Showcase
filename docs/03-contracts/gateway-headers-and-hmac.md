# Gateway Headers & HMAC

> Illustrative contract documentation. Header names shown here are prefixed
> with `X-Demo-` and are **not** the production names. Canonical signing
> strings, secret values, replay-window durations, and internal route paths are
> intentionally omitted.

## 1. Gateway-to-service context

After authenticating a request, the Identity & API Gateway injects a scoped
context for the downstream domain service. The downstream service treats these
values as authoritative and never trusts equivalent values supplied directly by
a client.

### 1.1 Illustrative context fields

| Illustrative header | Meaning | Example (fake) |
|---|---|---|
| `X-Demo-Actor` | Opaque actor/session handle | `actor_demo_42` |
| `X-Demo-Tenant` | Company/tenant identifier | `company_demo` |
| `X-Demo-Role` | Role within tenant | `staff` |
| `X-Demo-Superuser` | Superuser capability flag | `false` |
| `X-Demo-Department` | Department scope, if any | `dept_demo_01` |
| `X-Demo-Subscription` | Package + active/expiry summary | `package=demo; status=active` |
| `X-Demo-Channel` | Channel binding summary | `channel=meta; binding_ref=bind_demo_7` |
| `X-Demo-Request` | Correlation identifier | `req_demo_9f3a` |

> The actual gateway injects additional channel-specific fields (for example,
> Meta phone/WABA bindings or session handles). They are omitted from this
> showcase because their exact names and semantics are operational details.

### 1.2 Illustrative forwarded request

```http
GET /<capability-family>/<resource> HTTP/1.1
Host: api.example.com
X-Demo-Actor: actor_demo_42
X-Demo-Tenant: company_demo
X-Demo-Role: staff
X-Demo-Department: dept_demo_01
X-Demo-Request: req_demo_9f3a
```

For a browser-originated request the original client credentials are consumed
at the gateway; they are not required downstream. For an internal
service-to-service call, the caller instead attaches the signed envelope
described below.

### 1.3 Service rules

1. Reject tenant-scoped operations if tenant context is missing.
2. Never accept `X-Demo-Tenant` from a public/client request; strip and
   re-inject at the gateway.
3. Scope reads and writes by tenant; return not-found for cross-tenant access.
4. Propagate correlation identifiers through logs and async tasks.

## 2. Signed internal requests

Privileged internal endpoints require a timestamped HMAC-SHA256 signature.
The scheme is designed to be:

- **tamper-evident** — method, path, body, and optional forwarded context are
  covered by the signature,
- **time-bounded** — stale requests are rejected,
- **identity-aware** — receivers can restrict which caller services are
  accepted,
- **fail-closed** — missing or placeholder secrets reject the request.

### 2.1 Illustrative signing headers

| Illustrative header | Purpose | Example (fake) |
|---|---|---|
| `X-Demo-Signature` | Hex-encoded HMAC-SHA256 digest of the canonical envelope | `hex_demo_...` |
| `X-Demo-Timestamp` | Request timestamp used for freshness validation | `1700000000` |
| `X-Demo-Caller` | Caller service identifier | `outbound-api` |
| `X-Demo-Context-Digest` | Optional digest of forwarded gateway context | `sha256_demo_...` |

### 2.2 Canonical envelope concept

The signer builds a deterministic sequence from:

1. HTTP method (uppercased),
2. request path (including query where applicable),
3. timestamp string,
4. SHA-256 digest of the raw request body,
5. optional SHA-256 digest of a normalized map of forwarded context headers.

Fields are joined with a deterministic separator and signed with the shared
service secret using HMAC-SHA256. The receiver reconstructs the exact same
sequence from the incoming request and compares digests in constant time.

```text
signature = HMAC_SHA256(shared_secret, canonical_envelope)
```

> Separator, field order details, body-hash edge cases, and header-name
> normalization are implementation specifics and are not published here.

### 2.3 Verification sequence

```mermaid
sequenceDiagram
    autonumber
    participant Caller as Calling Service
    participant Receiver as Receiving Service

    Caller->>Caller: Build method, path, body digest, timestamp, context digest
    Caller->>Caller: Compute HMAC-SHA256 with shared secret
    Caller->>Receiver: Request + illustrative signature headers

    Receiver->>Receiver: Is shared secret configured and non-placeholder?
    alt Secret missing or placeholder
        Receiver-->>Caller: Reject (fail closed)
    else Secret configured
        Receiver->>Receiver: Check caller identifier against allow-list
        alt Caller not allowed
            Receiver-->>Caller: Reject
        else Caller allowed
            Receiver->>Receiver: Validate timestamp freshness window
            alt Stale or future-dated
                Receiver-->>Caller: Reject
            else Fresh
                Receiver->>Receiver: Recompute body digest and canonical envelope
                Receiver->>Receiver: Constant-time digest comparison
                alt Mismatch
                    Receiver-->>Caller: Reject
                else Match
                    Receiver->>Receiver: Process request
                    Receiver-->>Caller: Response
                end
            end
        end
    end
```

### 2.4 Failure responses

Illustrative error codes for internal callers:

| Status | Problem |
|---|---|
| 401 | Signature missing, malformed, mismatched, or stale |
| 403 | Caller not allow-listed or host restriction failed |
| 500 | Receiver misconfigured (for example, placeholder signing secret) |

Error bodies should be minimal and must not include the expected signature or
secret material.

## 3. Secret management and rotation

- The shared service secret is injected from deployment secret stores; it is
  never committed to the repository or baked into images.
- Receivers reject a known development placeholder string, preventing an
  accidental default from enabling insecure traffic.
- Rotation uses a two-phase rollout: deploy verifiers that accept both old and
  new secrets, roll signers to the new secret, then remove the old secret from
  verifiers.
- Each deployment environment uses a distinct secret.

## 4. Public route context

Public routes that still need account resolution (for example, a customer
callback or a file fetch) resolve ownership server-side from the token/fragment
they carry; they never accept a client-supplied company identifier as proof of
ownership.

## 5. Illustrative JSON payload for a signed internal call

```json
{
  "event": "account.state.changed",
  "tenant_ref": "company_demo",
  "account_ref": "acct_demo_17",
  "state": "connected",
  "observed_at": "2026-01-01T00:00:00Z",
  "signature_contract": {
    "algorithm": "HMAC-SHA256",
    "freshness": "short_window",
    "caller": "outbound-api"
  }
}
```

The `signature_contract` block is documentation-only; the real contract carries
signature metadata in transport headers, not in the body.

## 6. Related reading

- [Security Model](../01-architecture/security-model.md)
- [Gateway Request Lifecycle](../02-flows/gateway-request-lifecycle.md)
- [API Surface Overview](api-surface-overview.md)
- [ADR-003 — Signed Service Trust](../05-adrs/ADR-003-hmac-internal-service-trust.md)
