# Messaging & Chatbot Flow

> Conceptual flows for campaign dispatch, adaptive pacing, chatbot execution,
> and the live-support inbox. Internal symbol names and exact Graph error codes
> are omitted by design.

## 1. Outbound campaign paths

WHSender supports three conceptual campaign routes:

| Route | Entry | Delivery channel | Primary isolation |
|---|---|---|---|
| **Outbound API campaign** | Outbound API Service | Go Session Bridge or Meta template path | Dedicated outbound worker queue |
| **Extension campaign** | Extension Dispatch Service | Go Session Bridge | Dedicated extension worker queue |
| **Meta bulk campaign** | Meta Cloud Service | Meta Graph API | Meta bulk/retry queues, separate from live webhooks |

All three routes follow the same high-level shape:

1. Gateway authenticates and injects tenant context.
2. Service validates input, resolves sender/account, and creates a campaign
   record plus per-recipient rows.
3. Service enqueues asynchronous work; the HTTP request returns a process
   identifier.
4. Workers send recipients, persist per-recipient outcomes, and update campaign
   counters.
5. Pause/resume/cancel flags are checked between recipients.

## 2. Non-Meta outbound path

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as Identity & API Gateway
    participant API as Outbound/Extension Service
    participant FS as Media & File Service
    participant Q as Outbound Queue
    participant W as Campaign Worker
    participant BR as Go Session Bridge
    participant DB as Core Relational Cluster
    participant GW as Gateway State Store

    C->>G: Campaign request
    G->>API: Forward with identity/company context
    API->>API: Validate payload & resolve live sender session
    opt Attachment present
        API->>FS: Signed media upload
        FS-->>API: File reference
    end
    API->>DB: Create campaign + recipient log rows
    API->>Q: Enqueue campaign dispatch task
    API-->>G: Process identifier
    G-->>C: Accepted

    Q->>W: Dispatch campaign
    loop Each recipient
        W->>W: Check pause/cancel flags
        alt Paused or cancelled
            W->>DB: Mark pending/skipped state
        else Active
            W->>BR: Signed send text/media request
            BR-->>W: Message id or structured error
            W->>DB: Persist recipient outcome (sent / no session)
        end
    end
    W->>GW: Push account/session state changes on next flush
```

### 2.1 Process controls

- **Pause / resume** toggles a process-level flag checked before each recipient.
- **Cancel** marks remaining recipients as skipped/cancelled and stops the
  worker loop.
- **Repeat** creates a new process referencing the original content and
  recipients with fresh state.
- **Process status** endpoints aggregate counts from recipient records.

### 2.2 Account-state flush

Workers cache account/session state changes and periodically flush them to the
Identity & API Gateway through signed state updates. This avoids a synchronous
gateway write on every recipient while keeping the panel eventually consistent.

## 3. Meta bulk campaign and adaptive pacing

```mermaid
flowchart TD
    Create["Create Meta bulk campaign<br/>process + recipient rows"] --> Scheduler["Periodic bulk scheduler"]
    Scheduler --> Pick["Acquire pending work for a company"]
    Pick --> Mode{"Speed mode"}
    Mode -- "Fixed" --> Fixed["Send at configured rate"]
    Mode -- "Adaptive" --> Adaptive["Compute delay from health,<br/>cooldown & strike state"]
    Fixed --> Send["Send one recipient<br/>Meta Graph API"]
    Adaptive --> Send
    Send --> Result{"API outcome"}
    Result -- "Success" --> Update["Update recipient + counters"]
    Result -- "Rate limit" --> RL["Increase company cooldown<br/>record strike"]
    Result -- "Temporary block" --> TB["Enter temporary cooldown"]
    Result -- "Ecosystem cooldown" --> EC["Apply ecosystem cooldown<br/>with strike decay"]
    Result -- "Non-retryable recipient" --> Skip["Mark recipient skipped/failed"]
    Result -- "Unknown" --> Unknown["Backoff / record failure"]
    RL --> Update
    TB --> Update
    EC --> Update
    Skip --> Update
    Unknown --> Update
    Update --> Done{"Campaign finished?"}
    Done -- "No" --> Scheduler
    Done -- "Yes" --> Finalize["Finalize campaign status"]
```

### 3.1 Pacing state

Per-company adaptive state lives in cache Redis:

- **Cooldown** — a per-company delay window applied before the next send.
- **Strike count** — increments on rate-limit/temporary-block/ecosystem events
  and decays over a bounded period.
- **Health factor** — derived from recent success/failure ratio and quality
  signals.
- **Ecosystem cooldown** — a longer global-ish cooldown when Meta signals
  ecosystem-level throttling.

The exact delay schedule is an operational tuning parameter and is not
published in this showcase.

### 3.2 Error classes

| Class | Meaning | Campaign action |
|---|---|---|
| Rate limit | Sending rate exceeded for the number/business | Back off, increase cooldown, retry later |
| Temporary block | Number/business temporarily restricted | Pause sends for the company; retry later |
| Ecosystem cooldown | Platform-wide messaging restriction | Long cooldown with decay; avoid immediate retry |
| Non-retryable recipient error | Invalid/unreachable recipient | Mark recipient failed; continue |
| Unknown | Unclassified API error | Record error, bounded backoff or fail depending on policy |

### 3.3 Pause, resume, cancel

Campaign status flags are checked inside the send loop. Pausing stops new sends
without discarding pending recipients; resuming continues from pending rows;
cancelling marks remaining rows cancelled and prevents further scheduling.

## 4. Chatbot flow engine

```mermaid
sequenceDiagram
    autonumber
    participant Source as Channel Gateway<br/>(Meta webhook or Go bridge)
    participant CB as Chatbot Service
    participant DB as Dedicated Chatbot DB
    participant Redis as Cache Redis
    participant Flow as Flow Engine
    participant GW as Identity & API Gateway
    participant Out as Outbound Channel

    Source->>CB: Inbound event (signed)
    CB->>Redis: Message-level dedupe check
    alt Duplicate
        CB-->>Source: Acknowledge; skip
    else New message
        CB->>DB: Upsert room + customer session
        CB->>DB: Load active flow tree
        alt New conversation
            CB->>DB: Initialize customer at start block
        end
        CB->>Flow: Execute current/next block
        Flow->>Flow: Interpret node (message, condition,<br/>API, table, periodic, event)
        Flow->>GW: Fetch channel/account config (signed lookup)
        Flow-->>Out: Emit reply or handoff action
        Flow->>DB: Persist flow state, replay log, messages
        Flow-->>CB: Return flow state
        CB->>Redis: Mark message processed
        CB-->>Source: Acknowledge
    end
```

### 4.1 Inbound normalization

- Both Meta webhooks and Go bridge events are normalized into a common inbound
  shape: customer number, text/content, media reference, account/company scope,
  message identifier, and channel metadata.
- Status events (sent/delivered/read/failed) update existing message rows
  rather than creating new conversations.
- Coexistence echoes and state sync events are handled by dedicated handlers
  and do not trigger the customer flow as inbound customer messages.

### 4.2 Node execution

The visual flow engine traverses a tree of blocks. Conceptual node families:

| Node family | Behavior |
|---|---|
| **Message** | Send text, media, buttons, lists, or Meta template messages |
| **Condition** | Evaluate variables/conditions and branch to child blocks |
| **Input capture** | Wait for customer text or file before continuing |
| **Data** | Save/read customer variables; query/update data tables |
| **External API** | Call a configured HTTP endpoint with variable interpolation |
| **Time / country** | Branch based on schedule or customer country |
| **Periodic** | Re-evaluate on a schedule via async scheduler |
| **Event** | Trigger on inbound events or lifecycle changes |
| **Agent handoff** | Transfer conversation to staff inbox and mark room waiting |

The engine supports rewinding to a previous block via a configurable
restart command, and skips flow execution when the room's flow is inactive or
paused.

### 4.3 Channel selection for replies

The engine chooses an outbound path based on the account's active channel:

- **Go Session Bridge** when the account is served by a non-Meta session,
- **Meta Graph API** (including template/message retry helpers) when the account
  uses Meta Cloud API and has valid channel configuration.

Outbound sends are logged against the customer session and room so the inbox
shows a complete transcript.

## 5. Live-support inbox

```mermaid
flowchart LR
    Staff["Staff WebSocket client"] --> Router["Edge / Channels router"]
    Router --> Consumer["Inbox WebSocket consumer"]
    Consumer --> Auth["Resolve identity/company<br/>role & permissions"]
    Auth --> Groups["Join company/staff/room groups"]
    Consumer --> Actions["Staff actions:<br/>send, takeover, transfer,<br/>quick reply, rate, close"]
    Actions --> DB[("Dedicated Chatbot DB")]
    Actions --> Out["Outbound channel"]
    Events["Inbound events / bot replies"] --> Groups
    Groups --> Staff
    Sched["Periodic lifecycle tasks"] --> DB
```

### 5.1 Inbox capabilities

- Real-time room list, unread counts, and message updates over WebSocket.
- Staff takeover of a bot conversation, manual transfer between staff or
  departments, quick replies, ratings, notes, pinning, and room renaming.
- Ticket lifecycle: open, pending, closed; rooms can be auto-closed and
  reactivated by periodic tasks based on inactivity policies.
- Manager views for department/staff ticket counts, active staff, and staff
  connection events.
- Duplicate-session protection: a new socket for the same staff identity can
  force-disconnect the older connection.

### 5.2 Persistence

The chatbot domain stores rooms, tickets, message rows, customer flow state,
flow trees/blocks, quick replies, logs, and staff connection events in the
Dedicated Chatbot DB. Message state transitions (pending/sent/delivered/read/
failed) are updated in place as receipts arrive.

## 6. Operational guarantees

1. Live webhook and inbox paths remain isolated from bulk campaign queues.
2. Campaign state is durable in PostgreSQL; pacing/dedupe state in cache Redis
   is recoverable transients.
3. Inbound message deduplication prevents duplicate bot replies on webhook
   retries.
4. Cross-tenant access to rooms, campaigns, and files is rejected at the
   service boundary.
5. Outbound sends are idempotent at the recipient row level where message
   identifiers are recorded.

## 7. Related reading

- [WhatsApp Go Session Lifecycle](whatsapp-go-session-lifecycle.md)
- [Meta Onboarding & Webhooks](meta-onboarding-and-webhooks.md)
- [Queues & Celery Topology](../04-operations/queues-and-celery-topology.md)
- [Data & Caching](../01-architecture/data-and-caching.md)
