# ADR-004 — Isolated Meta Webhook Queue

## Status

Accepted.

## Context

Meta Cloud webhook events are latency-sensitive:

- Meta expects a fast acknowledgement and retries when the endpoint is slow or
  failing.
- Inbound customer messages feed the chatbot and live inbox; delays directly
  hurt user experience.
- Bulk campaigns and retry recovery can generate large task volumes.
- If webhook processing shares a queue/worker pool with bulk work, a campaign
  backlog or long retry task can cause head-of-line blocking and webhook
  timeouts.

## Decision

1. **Fast acknowledge at ingress** — verify the webhook signature over the raw
   body, enqueue a task, and return quickly.
2. **Dedicated live-webhook queue and worker pool** for inbound event
   processing and forwarding.
3. Tune the live pool for **fair scheduling and low prefetch**, with bounded
   concurrency/autoscaling so a slow task cannot reserve a large batch.
4. Keep **bulk campaign** and **retry recovery** work on separate queue families
   and worker pools.
5. Use cache-Redis deduplication keys plus a short in-flight lock to prevent
   duplicate side effects from Meta retries or concurrent workers.
6. Persist retryable failures in a Webhook Retry Store with bounded backoff and
   scheduled recovery.

## Consequences

### Positive

- Live inbound events remain responsive during bulk campaign bursts.
- Separate scaling: live webhooks can scale for latency; bulk workers scale for
  throughput.
- Low prefetch reduces head-of-line blocking and improves fairness.
- Duplicate deliveries are handled safely.
- Retry-store backlog is observable and recoverable without blocking live
  events.

### Negative

- More queues and worker pools to deploy, monitor, and drain.
- Retry-store records and dedupe/pacing keys add state complexity.
- The live pool must be sized carefully; too little concurrency can still back
  up under very high inbound volume.
- Retry recovery needs pacing/backoff to avoid hammering an unavailable
  downstream.

## Trade-offs and alternatives

| Alternative | Why not chosen |
|---|---|
| Single queue for all Meta work | Simplest operationally but vulnerable to head-of-line blocking and poor latency under campaign load |
| Process webhooks synchronously in the request | Avoids queue but risks webhook timeouts and retries under load; couples ingress latency to DB/chatbot availability |
| Unlimited live-webhook concurrency | Improves burst throughput but can overwhelm downstream chatbot/DB and cause cascading failures |
| Drop failures instead of retry store | Simpler but loses customer messages/status updates |

## Invariants

1. Live webhook workers consume only the live queue.
2. Bulk and retry workers never consume the live queue.
3. Ingress does not perform heavy semantic processing before acknowledging.
4. Every webhook task is idempotent via dedupe key/lock.
5. Webhook retry growth must alert operators.

## Related reading

- [Meta Onboarding & Webhooks](../02-flows/meta-onboarding-and-webhooks.md)
- [Queues & Celery Topology](../04-operations/queues-and-celery-topology.md)
- [ADR-001 — Dual Redis Isolation](ADR-001-dual-redis-isolation.md)
