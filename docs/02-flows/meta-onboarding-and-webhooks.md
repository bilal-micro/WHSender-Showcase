# Meta Onboarding & Webhooks

> Conceptual description of Meta Cloud API Embedded Signup, phone verification,
> coexistence activation, inbound webhook processing, deduplication, and retry
> recovery. Exact Graph error codes, header names, and operational timers are
> abstracted.

## 1. Onboarding state machine

The Meta Cloud Service drives a persisted onboarding run composed of ordered
steps. Each step records status, timing, retryability, request/response summary,
and error classification.

```mermaid
flowchart TD
    Start["Operator starts Embedded Signup"] --> Token["Resolve access token"]
    Token --> Discover["Discover phone number & WABA"]
    Discover --> Guard["Mode detection & cross-tenant guard"]
    Guard --> Webhook["Verify app webhook configuration"]
    Webhook --> Subscribe["Subscribe app to WABA"]
    Subscribe --> Verify{"Phone already verified / connected?"}
    Verify -- "No (Cloud API)" --> OTP["Request & verify phone OTP"]
    Verify -- "Yes" --> Register{"Needs registration?"}
    OTP --> Register
    Register -- "Cloud API" --> RegisterPhone["Register cloud phone with PIN"]
    Register -- "Coexistence" --> CoexSync["Activate coexistence syncs<br/>contacts & history"]
    RegisterPhone --> Persist["Persist connection state to gateway"]
    CoexSync --> Persist
    Persist --> Health["Post-connect health check"]
    Health --> Finalize["Finalize run status"]
    Finalize --> Done["connected / pending / degraded / failed"]
```

### 1.1 Ordered onboarding steps

| Order | Step | Retryable | Purpose |
|---|---|---|---|
| 1 | Account/WABA discovery | Yes | Resolve phone number ID, WABA, display number, business metadata |
| 2 | Mode & cross-tenant guard | Yes | Determine Cloud API vs. coexistence and block hijack attempts |
| 3 | Verify app webhook configuration | Yes | Confirm callback fields required for the selected mode |
| 4 | Subscribe app to WABA | Yes | Attach the app to the WABA with required overrides |
| 5 | Verify phone code | No | Confirm ownership/verification state; non-retryable once failed |
| 6 | Register cloud phone | Yes | Register a Cloud API number with PIN and data localization |
| 7 | Coexistence contact sync | Yes | Request contact synchronization for coexistence |
| 8 | Coexistence history sync | Yes | Request message history synchronization for coexistence |
| 9 | Sync panel state | Yes | Persist authoritative connection state into Identity & API Gateway |
| 10 | Post-connect health check | Yes | Verify phone status, platform type, subscribed apps, webhook config |

### 1.2 Token exchange and discovery

- Embedded Signup can provide either an authorization code or a direct access
  token.
- A code is exchanged for an access token, then the token is inspected to
  validate its identity and permissions.
- Phone/WABA details are resolved from the Graph API; if the token exposes a
  single number, it can be auto-selected. Operators can override the phone
  number ID when needed.

### 1.3 Mode selection and protection

The effective mode is either **Cloud API** or **coexistence**:

- Cross-tenant checks reject attempts to bind a phone number or WABA that is
  already owned by another company.
- Protection events are recorded on the run for audit and operator review.
- Cloud API registration is blocked when the phone is already connected or
  when protection rules disallow registration.
- Coexistence numbers are never registered as Cloud API numbers.

### 1.4 OTP verification

Phone verification is a two-step operator interaction:

1. Request an OTP for the target phone number; the run records a pending
   verification step.
2. Submit the OTP; the run records success or failure and recomputes overall
   status.

The verification step is not auto-retried because repeated OTP attempts can
lock the number. Operators may correct the input and start a new request.

### 1.5 Coexistence activation

Coexistence onboarding triggers app-state and history sync requests. Sync is
allowed only within a bounded post-onboarding window; once that window closes,
a new sync must be explicitly initiated by an operator or scheduled lifecycle.

### 1.6 Persistence and finalization

The Meta Cloud Service does not own the authoritative connection record. It
pushes connection state to the Identity & API Gateway through a signed internal
endpoint. If persistence fails, the onboarding run is finalized as failed even
if earlier Graph calls succeeded.

Final status is derived from step outcomes:

| Condition | Overall status |
|---|---|
| Any step failed | `degraded` |
| Required verification/registration still pending or warning | `pending` |
| Phone status unhealthy or restricted | `degraded` |
| Run still executing | `in_progress` |
| All required steps complete and healthy | `connected` |

### 1.7 Step retry

Retrying a single onboarding step:

1. Acquires a short-lived per-run/per-step lock in cache Redis.
2. Rejects non-retryable steps.
3. Re-executes only that step.
4. Re-syncs panel state and recomputes overall status.
5. Records the new attempt in step history.

## 2. Inbound webhook pipeline

```mermaid
sequenceDiagram
    autonumber
    participant M as Meta Cloud
    participant E as Edge Proxy
    participant MS as Meta Cloud Service
    participant Q as Live Webhook Queue
    participant W as Webhook Worker
    participant R as Cache Redis
    participant GW as Identity & API Gateway
    participant CB as Chatbot Service
    participant D as Meta Database
    participant RT as Retry Scheduler

    M->>E: POST webhook event
    E->>MS: Forward to webhook handler
    MS->>MS: Verify signature over raw body
    alt Enforcement enabled and signature invalid
        MS-->>M: Reject
    else Accepted
        MS->>Q: Enqueue live webhook task
        MS-->>M: Acknowledge quickly
    end

    Q->>W: Deliver live task
    W->>R: Check dedupe marker + acquire in-flight lock
    alt Duplicate or in-flight
        W-->>Q: Skip side effects
    else New event
        W->>D: Update bulk campaign statuses if applicable
        W->>D: Record classified debug event
        W->>GW: Resolve account/company via signed internal lookup
        alt Account resolution or dependancy unavailable
            W->>D: Persist retryable webhook record
        else Account resolved
            W->>CB: Forward normalized event (signed)
            alt Forward succeeds
                CB-->>W: Accepted
                W->>R: Mark delivered
            else Forward fails
                W->>D: Persist retryable webhook record
            end
        end
    end

    loop Scheduled recovery
        RT->>D: Select due retry records
        RT->>W: Re-dispatch with adaptive pacing
        W->>CB: Retry forward
    end
```

### 2.1 Signature verification

- The raw request body is used to verify the Meta signature.
- Enforcement is configurable; when enabled, invalid signatures are rejected
  immediately.
- Signature validity is recorded on the debug event even when enforcement is
  permissive, so operators can detect misconfiguration.

### 2.2 Fast acknowledge, asynchronous processing

Webhook ingress validates and enqueues quickly, then acknowledges Meta. All
semantic processing runs on the dedicated live-webhook worker pool so that
bulk campaign work cannot delay inbound customer messages.

### 2.3 Deduplication and in-flight locking

- A stable dedupe key is computed from the event identity.
- A short-lived in-flight lock prevents two workers from processing the same
  event concurrently.
- Successfully delivered events are marked in cache Redis so retries are
  skipped.
- A duplicate delivery is acknowledged without repeating side effects.

### 2.4 Event classification and debug recording

The worker classifies events into categories such as:

- inbound message,
- outbound status update,
- coexistence message echo,
- coexistence state sync,
- history sync,
- account/quality/template updates,
- test events.

For each event it records a sanitized debug row: event category, direction,
webhook field, message status, temporary IDs (with PII minimized), processing
status, signature validity, and error summary. Raw payload retention is bounded
and configurable.

### 2.5 Account resolution and forwarding

- The worker extracts the phone number ID / WABA ID and resolves the owning
  account through a signed internal endpoint on the Identity & API Gateway.
- If the account cannot be resolved or the downstream chatbot is unavailable,
  the event is persisted in the **Webhook Retry Store** with a failure reason.
- Successful resolution forwards a normalized payload to the Chatbot & Live
  Inbox Service, which runs the flow engine and updates live rooms.

### 2.6 Retry store and recovery

| Field (conceptual) | Purpose |
|---|---|
| Dedupe key | Prevents duplicate retry side effects |
| Sanitized request/headers/account snapshot | Allows replay without re-querying Meta |
| Failure reason / error summary | Distinguishes transient dependency failure from bad payload |
| Retry count / next attempt | Drives bounded backoff |
| Status | Pending, retrying, resolved, exhausted |

Retry behavior:

- A periodic scheduler selects due pending records and re-dispatches them with
  adaptive pacing and backoff.
- Operators can inspect failed webhooks, retry one, or resolve all through the
  connection console.
- Attempts are bounded; exhausted records remain visible for investigation.

## 3. Meta bulk campaign interaction

Webhook status updates are correlated with campaign recipient records:

- Delivery/read/failed statuses update the corresponding bulk log row.
- Process counters are recomputed from recipient outcomes.
- Failures are classified into conceptual classes (rate limit, temporary block,
  ecosystem cooldown, non-retryable recipient error, unknown) and influence
  pacing as described in [Messaging & Chatbot Flow](messaging-and-chatbot-flow.md).

## 4. Connection console capabilities

The operator console exposes:

- connection configuration and connect/import/retry/remove actions,
- live status refresh and coexistence sync triggers,
- phone OTP request/verify dialogs,
- onboarding run history with per-step detail and retry,
- debug event browser and per-event retry,
- retry-store inspection and bulk resolve,
- sanitized export of onboarding and webhook diagnostics,
- a redacted Graph API explorer for whitelisted read-only requests.

All console endpoints are reached through the Identity & API Gateway and are
tenant-scoped to the operator's company.

## 5. Failure handling summary

| Failure | Handling |
|---|---|
| Invalid webhook signature | Reject when enforced; record validity flag |
| Duplicate webhook | Skip side effects, acknowledge |
| Dependency unavailable during processing | Persist retry record; scheduled retry |
| Chatbot forward failure | Persist retry record with forward failure reason |
| Cross-tenant phone/WABA claim | Block onboarding, record protection event |
| Panel state persistence failure | Finalize onboarding as failed; step detail retained |
| OTP verification failure | Record failure; require operator-driven new attempt |
| Retry exhausted | Keep record visible; alert through health/operations surfaces |

## 6. Related reading

- [Security Model](../01-architecture/security-model.md)
- [Event & Webhook Schemas](../03-contracts/event-and-webhook-schemas.md)
- [ADR-004 — Isolated Webhook Queue](../05-adrs/ADR-004-isolated-meta-webhook-queue.md)
- [Queues & Celery Topology](../04-operations/queues-and-celery-topology.md)
