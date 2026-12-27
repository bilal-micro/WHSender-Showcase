# ADR-005 — Dual Channel WhatsApp (Meta & Go)

## Status

Accepted.

## Context

WHSender customers connect WhatsApp in two different ways:

1. **Meta Cloud API** — official WhatsApp Business Platform numbers with
   templates, webhooks, Embedded Signup onboarding, coexistence mode, and
   Graph API rate limits.
2. **Non-Meta WhatsApp sessions** — long-lived device-paired sessions managed
   by a Go service using a WhatsApp Web-style client library, with QR pairing,
   local session stores, media bridging, and inbound webhook forwarding.

Supporting only one channel would exclude a significant part of the customer
base. Building two separate products (chatbot, inbox, campaign UI) for each
channel would duplicate business logic and fragment the user experience.

## Decision

Use a **dual-channel architecture behind a unified domain layer**:

1. **Meta Cloud Service** owns:
   - Embedded Signup and connection console,
   - templates and Meta bulk campaigns,
   - inbound Meta webhook ingestion, dedupe, retry store, and forwarding,
   - Meta-specific error classification and adaptive cooldowns.
2. **Go Session Bridge Service** owns:
   - per-account device session stores and QR pairing,
   - session deduplication and periodic status sync,
   - text/media sending through active sessions,
   - inbound event/media forwarding.
3. **Chatbot & Live-Inbox Service** consumes a **normalized inbound event
   shape** from both channels and runs a single flow engine, room/ticket model,
   and real-time inbox.
4. **Identity & API Gateway** remains authoritative for account/company data
   and channel connection state; both channel services push verified state
   updates to it and resolve account metadata through signed internal calls.

Outbound sending chooses the channel based on the account's active connection
mode.

## Consequences

### Positive

- Customers can start with either channel and use one inbox/flow/campaign
  experience.
- Channel-specific failure domains are isolated: a Meta outage does not take
  down Go sessions, and vice versa.
- Meta-specific pacing/retry logic does not leak into the Go bridge.
- The normalized event contract keeps the chatbot engine channel-agnostic.
- Connection state has one authoritative owner (the gateway).

### Negative

- Two integrations and two onboarding paths to maintain.
- Event normalization must handle channel differences (media handling,
  statuses, coexistence echoes, group messages) carefully.
- Account state synchronization is eventually consistent across services.
- More operational surface: sessions, webhook queues, onboarding runs, and two
  sets of health checks.

## Trade-offs and alternatives

| Alternative | Why not chosen |
|---|---|
| Meta Cloud API only | Simpler architecture but excludes non-Meta customers and migration/coexistence scenarios |
| Separate products per channel | Strong channel isolation but duplicates inbox, flow, billing, and UI logic |
| Centralize channel logic in the chatbot service | Couples long-lived sessions and Meta webhooks into one service, increasing blast radius and scaling complexity |
| Store all session state in the gateway | Violates service ownership; the gateway should not manage long-lived client sessions/media |

## Invariants

1. Domain services treat the gateway-injected company/account scope as
   authoritative.
2. The Go bridge accepts only signed internal callers (health is the exception).
3. Inbound events from both channels are deduplicated and normalized before
   flow execution.
4. Channel-specific error handling/pacing stays inside the owning channel
   service.
5. Session teardown and rebuild are scoped to one account token and verified
   after cleanup.

## Related reading

- [WhatsApp Go Session Lifecycle](../02-flows/whatsapp-go-session-lifecycle.md)
- [Meta Onboarding & Webhooks](../02-flows/meta-onboarding-and-webhooks.md)
- [Messaging & Chatbot Flow](../02-flows/messaging-and-chatbot-flow.md)
- [System Overview](../01-architecture/system-overview.md)
