# Event & Webhook Schemas

> Illustrative, sanitized payload examples. All identifiers, domain names,
> tokens, and timestamps are placeholders. No real phone numbers, credentials,
> or internal error code lists are included.

## 1. Conventions

| Field pattern | Meaning |
|---|---|
| `*_ref` | Opaque identifier; never a database primary key or secret |
| `tenant_ref` | Company/workspace scope |
| `channel_ref` | Internal mapping for a connected phone/WABA |
| `occurred_at` | UTC ISO-8601 timestamp |
| `schema_version` | Contract version for additive evolution |
| `idempotency_key` | Stable key for deduplication |

Every accepted event should be:

1. signature-verified at the transport boundary,
2. deduplicated by `idempotency_key`/provider event identity,
3. persisted/forwarded asynchronously,
4. observable through sanitized debug rows.

## 2. Meta-style inbound message event

```json
{
  "object": "whatsapp_business_account",
  "schema_version": "demo-1",
  "entry": [
    {
      "entry_ref": "entry_demo_1",
      "changes": [
        {
          "field": "messages",
          "value": {
            "messaging_product": "whatsapp",
            "metadata": {
              "display_phone_ref": "phone_ref_demo_7",
              "phone_number_ref": "pn_ref_demo_7",
              "waba_ref": "waba_ref_demo_3"
            },
            "contacts": [
              {
                "profile": { "name": "Demo Customer" },
                "wa_ref": "recipient_ref_demo_1"
              }
            ],
            "messages": [
              {
                "from_ref": "recipient_ref_demo_1",
                "id_ref": "msg_ref_demo_101",
                "timestamp_ref": "1700000000",
                "type": "text",
                "text": { "body": "Hello from the demo example" }
              }
            ]
          }
        }
      ]
    }
  ]
}
```

### 2.1 Normalization notes

- The webhook worker extracts contact, message, and channel references, then
  classifies the event (inbound message, status update, coexistence echo,
  history sync, account/quality update, etc.).
- Raw provider payloads are retained only for bounded diagnostics and are
  sanitized/minimized in exports.
- The normalized forward to the Chatbot & Live-Inbox Service is signed and
  tenant-scoped.

## 3. Delivery status update

```json
{
  "object": "whatsapp_business_account",
  "entry": [
    {
      "changes": [
        {
          "field": "messages",
          "value": {
            "metadata": {
              "phone_number_ref": "pn_ref_demo_7",
              "waba_ref": "waba_ref_demo_3"
            },
            "statuses": [
              {
                "id_ref": "msg_ref_demo_101",
                "status": "delivered",
                "recipient_ref": "recipient_ref_demo_1",
                "timestamp_ref": "1700000010",
                "conversation": {
                  "origin": "demo_campaign",
                  "expiration_ref": "1700003600"
                },
                "pricing": {
                  "billable": true,
                  "category": "demo_service"
                }
              }
            ]
          }
        }
      ]
    }
  ]
}
```

Status values follow the provider's state model (sent, delivered, read,
failed). The worker updates the matching message row and, for campaigns, updates
the recipient log and process counters.

## 4. Go Session Bridge normalized inbound event

```json
{
  "schema_version": "demo-1",
  "event_type": "message.inbound",
  "tenant_ref": "company_demo",
  "account_ref": "acct_demo_17",
  "channel_ref": "bridge_ref_demo_4",
  "from_ref": "recipient_ref_demo_1",
  "to_ref": "phone_ref_demo_7",
  "message_ref": "msg_ref_demo_201",
  "occurred_at": "2026-01-01T00:00:00Z",
  "is_from_me": false,
  "is_group": false,
  "push_name": "Demo Customer",
  "content": {
    "type": "text",
    "text": "Hello from the bridge example"
  },
  "media": null,
  "provenance": {
    "source": "go-session-bridge",
    "signature_required": true
  }
}
```

### 4.1 Media-bearing variant

```json
{
  "schema_version": "demo-1",
  "event_type": "message.inbound",
  "tenant_ref": "company_demo",
  "account_ref": "acct_demo_17",
  "from_ref": "recipient_ref_demo_1",
  "message_ref": "msg_ref_demo_202",
  "occurred_at": "2026-01-01T00:00:05Z",
  "is_from_me": false,
  "is_group": false,
  "content": {
    "type": "image",
    "caption": "Demo attachment"
  },
  "media": {
    "file_ref": "file_ref_demo_55",
    "mime_type": "image/png",
    "file_name": "demo-image.png",
    "public_url_ref": "demo-file-reference",
    "download_size_limit_applied": true
  }
}
```

The media is downloaded by the bridge with a hard size bound, uploaded to the
Media & File Service via a signed request, and referenced by `file_ref`.

## 5. Campaign recipient event (illustrative internal record)

```json
{
  "schema_version": "demo-1",
  "event_type": "campaign.recipient.updated",
  "tenant_ref": "company_demo",
  "process_ref": "proc_demo_0142",
  "recipient_ref": "recipient_ref_demo_1",
  "channel": "meta",
  "message_ref": "msg_ref_demo_301",
  "state": "failed",
  "error_class": "rate_limit",
  "attempt_ref": 2,
  "occurred_at": "2026-01-01T00:01:00Z"
}
```

Error classes are conceptual (`rate_limit`, `temporary_block`,
`ecosystem_cooldown`, `non_retryable_recipient`, `unknown`). They drive campaign
pacing and retry policy but do not expose provider-specific operational codes.

## 6. Retryable webhook record (conceptual)

```json
{
  "schema_version": "demo-1",
  "idempotency_key": "whk_demo_abc123",
  "received_at": "2026-01-01T00:00:00Z",
  "failure_reason": "chatbot_forward_unavailable",
  "status": "pending_retry",
  "attempt_count": 1,
  "next_attempt_hint": "backoff",
  "request_summary": {
    "phone_number_ref": "pn_ref_demo_7",
    "waba_ref": "waba_ref_demo_3",
    "event_class": "message_receive",
    "signature_valid": true
  },
  "account_resolution": {
    "tenant_ref": "company_demo",
    "account_ref": "acct_demo_17"
  }
}
```

`request_summary` is a minimized representation; raw payloads are not exposed
in public examples or diagnostic exports.

## 7. Onboarding step event (illustrative internal record)

```json
{
  "schema_version": "demo-1",
  "event_type": "onboarding.step.updated",
  "tenant_ref": "company_demo",
  "run_ref": "run_demo_9001",
  "step_key": "phone_verification",
  "step_order": 5,
  "status": "pending",
  "retryable": false,
  "attempt_count": 1,
  "started_at": "2026-01-01T00:00:00Z",
  "finished_at": null,
  "summary": {
    "mode": "cloud_api",
    "verification_required": true
  },
  "error_class": null
}
```

Onboarding run records aggregate steps into an overall status:
`connected`, `pending`, `degraded`, `in_progress`, or `failed`.

## 8. Error payload convention

```json
{
  "ok": false,
  "error": {
    "code": "forbidden_scope",
    "message": "The requested resource is not available in this workspace.",
    "request_ref": "req_demo_9f3a"
  }
}
```

Errors never include stack traces, SQL, internal addresses, or secret material.

## 9. Related reading

- [Meta Onboarding & Webhooks](../02-flows/meta-onboarding-and-webhooks.md)
- [Messaging & Chatbot Flow](../02-flows/messaging-and-chatbot-flow.md)
- [API Surface Overview](api-surface-overview.md)
- [Gateway Headers & HMAC](gateway-headers-and-hmac.md)
