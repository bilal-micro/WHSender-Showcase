# ADR-003 — Signed Service Trust

## Status

Accepted.

## Context

Most domain services run on a private container network and trust the identity
context injected by the Identity & API Gateway. However:

- Network location alone does not prove caller identity; any compromised or
  misconfigured container on the private network could call privileged internal
  endpoints.
- Forwarded gateway context (tenant, actor, role, channel binding) must not be
  forgeable or stale.
- Internal callbacks (onboarding state sync, file export/restore, webhook
  forwarding, account lookups) carry sensitive operations and sometimes large
  bodies.
- Services are implemented in multiple languages, so the signing scheme must be
  simple to implement consistently.

## Decision

Require **timestamped HMAC-SHA256 request signing** for privileged
service-to-service calls:

1. The caller signs a deterministic canonical envelope covering:
   - HTTP method,
   - request path (and query where applicable),
   - timestamp,
   - SHA-256 hash of the raw request body,
   - optional SHA-256 hash of a normalized forwarded-context header map.
2. Signature metadata travels in dedicated internal headers (exact names are
   not published in this showcase).
3. The caller advertises a service identifier; receivers may restrict accepted
   callers through an allow-list compared in constant time.
4. Receivers enforce a short timestamp freshness window to reject replay.
5. Receivers **fail closed** when the shared secret is missing or still a
   development placeholder.
6. Where possible, receivers also verify the request originated from an allowed
   internal host/interface.

## Consequences

### Positive

- Tamper-evident internal requests; changing method, path, body, or forwarded
  context invalidates the signature.
- Replay of captured requests is bounded by the freshness window.
- Caller allow-lists provide defense in depth beyond network segmentation.
- Fail-closed behavior prevents accidental insecure deployment with defaults.
- Scheme is language-neutral and cheap to implement in Python and Go.

### Negative

- Shared-secret rotation requires coordinated rollout of signers and verifiers.
- Receivers must buffer or hash the raw body before parsing to verify
  signatures; streaming endpoints need a documented signing strategy.
- System clocks must be reasonably synchronized across containers.
- Debugging signature mismatches requires careful canonicalization discipline
  and good logs (without logging secrets).

## Trade-offs and alternatives

| Alternative | Why not chosen |
|---|---|
| Trust the private network only | Insufficient against container compromise/misconfiguration and accidental exposure |
| mTLS / service mesh identity | Stronger long-term option, but higher operational complexity for current deployment; can supersede this ADR later |
| Static bearer tokens between services | Easier to implement but readily replayable and harder to scope per request/body |
| Per-service asymmetric signatures | Avoids shared-secret distribution but adds key management and verification complexity |

## Invariants

1. Never disable verification because a request "came from inside".
2. Never accept a development placeholder secret in any environment.
3. Never log the shared secret, signature preimage, or raw auth headers.
4. Add a new caller service identifier to receiver allow-lists as part of
   deployment, not as an afterthought.
5. Rotate using a two-secret acceptance window, then remove the old secret.

## Related reading

- [Security Model](../01-architecture/security-model.md)
- [Gateway Headers & HMAC](../03-contracts/gateway-headers-and-hmac.md)
- [Gateway Request Lifecycle](../02-flows/gateway-request-lifecycle.md)
