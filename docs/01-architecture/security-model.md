# Security Model

> High-level security architecture. No real header names, key prefixes,
> canonical signing strings, secrets, hostnames, or replay-window values are
> reproduced here.

## 1. Trust boundaries

| Boundary | Who is on each side | Primary control |
|---|---|---|
| **Client → Edge** | Untrusted browser/API client to edge proxy | TLS termination, host/path routing, request size limits at the edge |
| **Edge → Gateway** | Edge proxy to Identity & API Gateway | Gateway authentication, authorization, subscription validation |
| **Gateway → Domain Service** | Trusted gateway to internal service | Gateway-injected identity/tenant context; services never trust raw client-supplied scope |
| **Service ↔ Service** | Internal services and workers | Timestamped HMAC-SHA256 request signing with caller allow-lists, fail-closed |
| **Service ↔ Data** | Services to databases/caches/volumes | Private network segmentation, scoped credentials, no direct cross-domain table access |

## 2. Edge authentication

Every non-public request reaching the Identity & API Gateway is resolved to a
principal before forwarding. Two credential families are supported:

1. **Prefixed API key** — a public prefix identifies the key record, while
   only a hash of the secret is stored at rest. Verification compares the
   computed hash using a constant-time comparison and checks active/expiry
   status.
2. **Bearer JWT** — signed token verified by the gateway; the token subject is
   mapped to an active account and role/superuser context.

After credential resolution the gateway checks that the account's subscription
is active, unexpired, and in a supported package. Role and superuser checks are
applied per route family.

Public edge routes are an explicit allow-list (health checks, selected file
fetching, selected webhook/customer endpoints). Everything else requires
authentication.

## 3. Tenant and identity context propagation

The gateway resolves the authenticated principal and injects a scoped context
before forwarding to a domain service. Conceptually, the injected context
carries:

- user/account identity and opaque session handle,
- company/tenant identifier,
- role, superuser flag, and department scope,
- subscription package/status metadata,
- channel-specific binding context (Meta/WABA/phone mapping or session token),
- optional notification/routing metadata.

Rules for domain services:

- **Never derive tenant scope from raw client input** if gateway-injected
  context is present.
- **Scope every query** by company/tenant token and, where applicable,
  department or staff ownership.
- **Return not-found rather than cross-tenant existence** for unauthorized
  reads.
- **Propagate only the context needed** downstream; do not forward unrelated
  credentials.

## 4. Service-to-service trust

Internal endpoints are not considered safe merely because they are on the
private network. Privileged calls between services use a shared-secret HMAC
scheme:

- **Request signing** — the caller signs a canonical envelope containing the
  HTTP method, request path, timestamp, body hash, and optional hash of
  forwarded proxy context, using HMAC-SHA256.
- **Caller identity** — the caller advertises a service identifier; receivers
  can restrict accepted callers via an allow-list compared in constant time.
- **Replay protection** — a short freshness window rejects stale signed
  requests.
- **Fail-closed verification** — if the shared secret is missing or still a
  development placeholder, receivers reject the request instead of allowing it.
- **Host restriction** — internal callers also verify that the request arrived
  from an allowed internal host/interface where the platform supports it.

The shared secret is injected at deployment time and rotated through a
coordinated rollout of signers and verifiers.

## 5. Webhook trust

| Source | Verification | Failure behavior |
|---|---|---|
| Meta Cloud webhooks | Signature computed over the raw request body using the Meta app secret; enforcement can be configured to reject invalid signatures | Reject when enforcement is enabled; record signature validity for diagnostics |
| Go Session Bridge inbound events | HMAC-signed by the bridge; internal caller allow-list and signed headers | Reject unsigned or stale requests |
| Cross-service callback/retry flows | Signed internal calls | Reject and surface as failed request for retry/audit |

Webhook handlers must:

1. Verify the signature over the exact raw body before parsing semantics.
2. Deduplicate by a stable event/message key with a short in-flight lock.
3. Persist an auditable event record with validity status and sanitized payload
   preview.
4. Hand off heavy processing to the isolated live-webhook worker pool.

## 6. Cross-tenant protection

Sensitive transitions include an explicit cross-tenant guard:

- **Meta onboarding** verifies that the phone/WABA being connected is not
  already bound to a different tenant and records protection events on the
  onboarding run. Ambiguous ownership blocks the transition.
- **WhatsApp session controls** resolve the staff member to its account token
  before calling the session bridge; the bridge re-verifies the account context
  before pairing or tearing down a session.
- **File access** requires either a signed internal caller or a gateway-issued
  identity whose company matches the file owner.
- **Inbox and campaign operations** authorize the process/room/ticket against
  the requester's company and role before mutation.

## 7. Secret and credential hygiene

- API key secrets are stored as hashes; the plaintext secret is shown only at
  creation time.
- Service tokens, database passwords, Meta app secrets, and signing secrets are
  supplied through environment/secret injection, never hardcoded.
- Debug exports and onboarding dumps are treated as sensitive because they may
  contain phone numbers or tokens; production exports must be redacted or
  access-controlled.
- Browser sessions use hardened cookie attributes when served over TLS and a
  bounded session age.
- Password policy enforces a minimum length and rejects phone-number-derived
  passwords.

## 8. Failure and degradation behavior

| Condition | Expected behavior |
|---|---|
| Missing/invalid credentials | Authentication failure; no forwarding |
| Expired subscription | Authorization failure with a clear client error |
| Invalid signature on internal endpoint | Reject; audit if possible |
| Placeholder signing secret | Reject (fail closed) |
| Downstream service unreachable | Return a normalized upstream-unavailable response; do not leak stack traces |
| Webhook duplicate | Acknowledge and skip side effects; record dedupe outcome |
| Cache unavailable | Recompute from database; do not fall back to cross-tenant access |

## 9. Related reading

- [Gateway Request Lifecycle](../02-flows/gateway-request-lifecycle.md)
- [Gateway Headers & HMAC](../03-contracts/gateway-headers-and-hmac.md)
- [ADR-003 — Signed Service Trust](../05-adrs/ADR-003-hmac-internal-service-trust.md)
- [Meta Onboarding & Webhooks](../02-flows/meta-onboarding-and-webhooks.md)
