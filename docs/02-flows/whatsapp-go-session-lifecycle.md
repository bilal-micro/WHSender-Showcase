# WhatsApp Go Session Lifecycle

> Conceptual lifecycle of the Go Session Bridge Service for non-Meta WhatsApp
> sessions: pairing, QR delivery, status synchronization, deduplication,
> inbound event forwarding, teardown, and rebuild.

## 1. Responsibilities

The Go Session Bridge Service owns long-lived WhatsApp client sessions that do
not run through the Meta Cloud API. It:

- creates and persists per-account session stores on a dedicated volume,
- generates pairing QR codes and reports connection state,
- sends text and media through active sessions,
- forwards inbound messages and receipts to the Chatbot & Live-Inbox Service,
- exposes only signed internal endpoints to callers on the private network.

The bridge does not own account/company truth; that remains in the Identity &
API Gateway. It resolves account metadata through signed internal lookups and
pushes verified state changes back to the gateway.

## 2. Session control flow

```mermaid
sequenceDiagram
    autonumber
    participant Staff as Staff Panel UI
    participant GW as Identity & API Gateway
    participant BR as Go Session Bridge
    participant Store as Session Volume
    participant CB as Chatbot Service
    participant FS as Media & File Service

    Staff->>GW: Initiate pairing for staff member
    GW->>GW: Resolve staff → account token; scope company
    GW->>BR: Signed connect request
    BR->>Store: Open or create device session
    BR-->>GW: Pairing started
    GW-->>Staff: Pairing accepted

    loop Pairing pending
        BR->>BR: Generate QR event when device requests it
        BR-->>GW: Signed QR state update
        GW->>GW: Persist QR/state for staff account
        Staff->>GW: Poll QR / status
        GW->>BR: Signed QR / status lookup
        BR-->>GW: QR or connected status
        GW-->>Staff: Render QR or connected state
    end

    BR->>Store: Persist paired session
    BR-->>GW: Signed connected state update
    GW->>GW: Mark staff session connected

    loop Periodic health sync
        BR->>BR: Compare live session state vs. notified state
        BR-->>GW: Signed state update when changed
        GW->>GW: Reconcile account/staff flags
    end

    BR->>CB: Signed inbound event (after media handling)
    BR->>FS: Signed media upload when needed
    CB-->>BR: Acknowledge or fail (retryable)
```

## 3. Pairing and QR lifecycle

### 3.1 Initiation

1. A staff member starts pairing from the panel UI.
2. The Identity & API Gateway resolves the staff record to the owning account
   token, verifies company scope, and signs a connect request to the bridge.
3. The bridge creates or opens a device store for that account token and starts
   a connection attempt.
4. The initial request returns quickly; pairing progress is observed by polling.

### 3.2 QR delivery

- When the underlying client emits a QR code, the bridge associates it with the
  account token and sends a signed state update to the gateway.
- The gateway persists the QR representation and status on the account record.
- The panel polls the gateway; when the bridge reports `connected`, the gateway
  reports connected instead of a stale QR.
- Unpaired states are tracked explicitly so the UI can display a clear
  "not paired" state and allow retry.

### 3.3 Startup recovery

On service startup the bridge:

- reconnects previously persisted sessions after a short delay,
- normalizes stored session files,
- deduplicates sessions that represent the same phone number,
- keeps the newest valid session per normalized number and evicts older
  duplicate tokens.

Pairing success also triggers eviction of duplicate sessions for the same
normalized number to prevent two tokens from fighting over one WhatsApp
identity.

## 4. Periodic status synchronization

A background loop runs at a bounded interval and:

1. Compares the live connection state of every managed session with the last
   state successfully reported to the gateway.
2. For changed or uncertain states, sends a signed state update to the gateway.
3. Lets the gateway reconcile staff/account flags (connected, disconnected,
   stale duplicate accounts) and clear stale states.

This makes the gateway eventually consistent with the bridge while keeping the
bridge as the source of live session truth.

## 5. Outbound send path

Outbound sends from the Outbound API Service, Extension Dispatch Service, and
Chatbot Service reach the bridge through signed internal requests:

| Operation | Input (conceptual) | Bridge behavior |
|---|---|---|
| Send text | account token, recipient, text, optional group flag | Resolve active session; send; return message identifier |
| Send media | account token, recipient, media URL or uploaded file reference, caption | Enforce download size limit; resolve MIME/dimensions; send via active session |
| Group send | account token, group identifier, content | Route through group-specific helper path |

Before sending, the bridge validates the caller, loads the live session entry,
and rejects requests for disconnected or unknown accounts with a structured
error. Outbound media from a remote URL is downloaded with a configured size
limit before upload to the WhatsApp session.

## 6. Inbound message and receipt flow

```mermaid
flowchart LR
    E["WhatsApp event"] --> H["Session event handler"]
    H --> Skip{"From me or group?"}
    Skip -- "Yes / not forwarded" --> Drop["Ignore for forwarding"]
    Skip -- "No" --> Resolve["Resolve account/company<br/>via signed gateway lookup"]
    Resolve --> Media{"Has media?"}
    Media -- "Yes" --> Limit["Download with size limit"]
    Limit --> Upload["Signed upload to Media & File Service"]
    Upload --> Payload["Build normalized event payload"]
    Media -- "No" --> Payload
    Payload --> Dedupe["Sign and forward to Chatbot Service"]
    Dedupe --> Ack{"Downstream accepted?"}
    Ack -- "Yes" --> Done["Record success"]
    Ack -- "No" --> Retry["Surface retryable failure"]
```

### 6.1 Inbound normalization

The normalized payload includes:

- account token and company scope,
- sender/recipient identifiers (sanitized in public examples),
- message identifier, timestamp, and text/content summary,
- media type, MIME type, file name, and a reference to the uploaded file,
- group flag/name and push name where applicable.

### 6.2 Media handling

1. Download the media from the session with a hard size guard.
2. Upload it to the Media & File Service through a signed multipart request.
3. Include the resulting file URL/identifier in the normalized event.

Media download failures are isolated: the text portion of an event can still be
forwarded, and failures are recorded for diagnostics.

### 6.3 Receipts

Delivery/read receipts update message state and are forwarded to the Chatbot
Service so live-inbox message rows reflect the latest status.

## 7. Disconnect, teardown, and rebuild

### 7.1 Disconnect

1. Resolve all identifiers for the target session (paired phone JID and/or
   account token).
2. If the session was paired, disconnect and log out the device; if it was
   never paired, skip logout.
3. Purge the local session store.
4. Remove associated session files.
5. Verify the session is no longer live.
6. Notify the gateway of the disconnected/evicted state.

### 7.2 Rebuild

1. Terminate the in-memory client entry for the account token.
2. Remove orphaned session files that are not attached to a valid session.
3. Reconnect from an empty state, producing a fresh pairing flow.

### 7.3 Failure handling

| Failure | Handling |
|---|---|
| Caller not allow-listed or signature invalid | Reject |
| Unknown/disconnected account | Structured not-connected error |
| QR poll before any QR exists | Return current status; UI shows waiting state |
| Duplicate session for same number | Keep newest; evict older token |
| Media download exceeds limit | Reject media; record failure |
| Gateway state push fails | Keep local state; periodic sync retries reported state |
| Inbound forward fails | Record retryable failure; surface for operations |

## 8. Operational boundaries

- Session files and downloaded media live on a dedicated persistent volume and
  are not part of the published documentation artifact.
- The bridge has one public health endpoint; all session controls and send
  operations require signed internal callers.
- Session teardown must not delete another account's session files; cleanup is
  scoped by account token and verified after deletion.

## 9. Related reading

- [Messaging & Chatbot Flow](messaging-and-chatbot-flow.md)
- [Security Model](../01-architecture/security-model.md)
- [ADR-005 — Dual Channel WhatsApp](../05-adrs/ADR-005-dual-channel-whatsapp-meta-and-go.md)
- [Data & Caching](../01-architecture/data-and-caching.md)
