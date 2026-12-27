# Backup, Restore & Retention

> Conceptual operational model. Exact cron times, retention day counts,
> script flags, container names, and archive filenames are intentionally omitted.

## 1. Objectives

Backup and retention exist to provide:

- **Recoverability** for relational clusters, the audit log store, and uploaded
  media,
- **Consistency** by draining writers in a controlled order before a
  full-system backup,
- **Flexibility** between local backup storage and S3-compatible object storage,
- **Lifecycle hygiene** through scheduled retention cleanup of aged files and
  bounded log/debug retention,
- **Auditability** of every backup, restore, and retention run.

## 2. Graceful drain before maintenance

Some maintenance operations (full-system backup, schema migration, major
upgrade) need a quiet write plane. WHSender uses an ordered graceful drain
instead of stopping everything at once.

### 2.1 Drain order (stop)

```mermaid
flowchart TD
    A["1. Pause alerting"] --> B["2. Pause periodic schedulers"]
    B --> C["3. Drain asynchronous workers"]
    C --> D["4. Drain application writers (optional, full maintenance only)"]
    D --> E["5. Run backup / migration / restore with data plane intact"]
```

1. **Alerting first** — prevents false worker-health alerts during planned
   maintenance.
2. **Schedulers next** — stops new periodic tasks from being enqueued.
3. **Workers** — let in-flight tasks finish or fail cleanly; stop accepting new
   work.
4. **Application writers (optional)** — only for operations that require a
   completely quiet write plane. Read-only/control-plane services can remain up
   when safe.

**Never stop the data plane** (databases, poolers, Redis instances) during a
drain. Stopping data stores would make backup/restore impossible and break
health probes.

### 2.2 Start order

Restart is the reverse of the recorded drain state:

1. Application writers,
2. Workers,
3. Schedulers,
4. Alerting.

A drain tool records which components were stopped so restart restores only
those components.

### 2.3 Drain safeguards

- A hard deny-list protects databases, poolers, and Redis from accidental stop.
- A status view reports which managed components are running/stopped and which
  queue families are known.
- A dry-run/report mode should be used before maintenance windows.

## 3. Backup targets

| Target | Method | Notes |
|---|---|---|
| **Core Relational logical databases** | Logical dump per database | Captures schema + data for gateway, outbound, extension, and Meta domains |
| **Dedicated Chatbot DB** | Logical dump | Captures flow, room, ticket, and message state |
| **Audit log store** | Consistent snapshot of the embedded log DB | Captures request/error/health records |
| **Media & File storage** | Signed internal export | Streams a hot snapshot of metadata + files into a temporary archive |
| **Deployment manifest** | Generated metadata | Records target list, timestamps, sizes, checksums, and tool versions |

Credentials and environment secrets are **not** bundled into backup archives;
restore expects deployment-managed configuration to be provided separately.

## 4. Backup pipeline

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operator / Scheduler
    participant BK as Backup Orchestrator
    participant DB as Relational Clusters
    participant LOG as Audit Log Store
    participant FS as Media & File Service
    participant DEST as Local / Object Storage

    Op->>BK: Request backup (manual or scheduled)
    BK->>BK: Create backup record (status running)
    BK->>DB: Dump each selected logical database
    BK->>LOG: Snapshot audit log store
    BK->>FS: Signed export request
    FS-->>BK: Stream media archive
    BK->>BK: Build manifest with checksums
    BK->>BK: Create compressed archive
    BK->>DEST: Deliver archive
    BK->>BK: Apply retention/prune policy
    BK->>BK: Finalize backup record (success / failed)
```

### 4.1 Backup record

Each run records:

- trigger type (manual/scheduled),
- requesting operator (for manual runs),
- selected targets and per-target status,
- destination and stored object path/key,
- archive size and SHA-256 checksum,
- start/finish timestamps,
- error summary on failure.

### 4.2 Destinations

- **Local destination** — writes to the backup volume mounted into the backup
  domain.
- **Object-storage destination** — writes an S3-compatible object under a
  configured prefix using credentials from the deployment environment.
- A destination failure does not delete the local temporary archive until the
  run is finalized.

### 4.3 Pruning

After a successful backup, the orchestrator prunes older archives according to
the schedule's retention count for that destination. Pruning never removes the
archive just created, and never runs after a failed backup.

## 5. Restore pipeline

```mermaid
flowchart TD
    Select["Select backup archive<br/>local upload or object storage"] --> Inspect["Inspect archive + manifest"]
    Inspect --> Validate{"Manifest, member paths,<br/>checksums valid?"}
    Validate -- "No" --> Fail["Reject restore; record failure"]
    Validate -- "Yes" --> Safety["Create pre-restore safety backup"]
    Safety --> Drain["Graceful drain of writers"]
    Drain --> RestoreDB["Restore selected relational targets"]
    RestoreDB --> RestoreLog["Restore audit log store"]
    RestoreLog --> RestoreFS["Restore media & file tree"]
    RestoreFS --> Hooks["Run post-restore hooks / migrations"]
    Hooks --> Verify["Verify service health + key reads"]
    Verify --> Start["Restart writers → workers → schedulers → alerting"]
    Start --> Done["Finalize restore record"]
```

### 5.1 Restore safeguards

1. **Inspect before extract** — validate archive members, reject path traversal
   and unexpected entry types.
2. **Verify checksums** against the manifest before modifying data.
3. **Safety backup first** — by default, take a pre-restore backup so a failed
   restore can be reversed.
4. **Select targets** — operators may restore a subset (for example, only the
   audit log store or only media) when the dependency graph allows it.
5. **Order matters** — restore data stores before services that depend on them;
   run any required schema migrations after relational restore.
6. **Audit every restore** — record source, selected targets, per-target
   status, and post-restore checks.

### 5.2 Media restore

The Media & File Service restore endpoint accepts a signed request carrying the
expected archive checksum, validates members, and restores the tree under a
safe extraction root. It rejects traversal entries and oversized archives.

## 6. Retention and cleanup

### 6.1 File retention policy

Media and generated reports are eligible for retention cleanup when:

- a policy is enabled,
- the file's category is included in the policy,
- the file's expiry/creation age exceeds the configured threshold.

Policies support:

- **dry-run mode** (default) to preview candidates without deletion,
- per-category selection,
- run history with deleted count, freed bytes, failures, and detail samples.

### 6.2 Debug/log retention

- Meta webhook debug events are retained for a bounded window and cleaned by a
  scheduled task.
- The public showcase does not publish the exact retention windows.
- Operational exports are sanitized and access-controlled.

### 6.3 Backups retention

- Scheduled backup configuration stores the destination and archive retention
  count.
- Old archives are pruned only after a verified successful backup.
- Restore safety backups follow the same retention policy unless explicitly
  preserved.

## 7. Full-system migration backup

For host/cloud migrations, an auxiliary script suite can capture:

- full SQL dumps and schemas,
- static/media trees,
- the audit log database,
- persistent volumes,
- runtime configuration **by reference only** (never secret values in the
  public artifact).

It supports optional worker quiesce, dry-run preview, bundling, and upload to
remote object storage. The reverse restore script validates the bundle before
applying it and can skip configuration or service startup.

## 8. Failure handling

| Failure | Behavior |
|---|---|
| A database dump fails | Mark target failed; backup status failed; do not prune |
| Media export fails | Mark target failed; preserve partial logs for diagnosis |
| Destination upload fails | Keep local temporary archive for retry; mark failed |
| Checksum mismatch on restore | Reject before modifying data |
| Restore interrupted | Safety backup retained; operator re-runs from clean drain state |
| Retention dry-run | Report only; no deletion |
| Retention deletion failure | Record per-file failure; continue remaining candidates; summarize |

## 9. Security and compliance notes

- Backups contain business data and must be encrypted at rest by the storage
  layer and access-controlled to operators only.
- Restore uploads require superuser authorization and signed internal calls to
  file export/restore endpoints.
- No production secrets, tokens, or environment files are included in backup
  archives.
- Public documentation omits exact schedules, thresholds, and file naming.

## 10. Related reading

- [Data & Caching](../01-architecture/data-and-caching.md)
- [ADR-006 — SQLite Log Router Separation](../05-adrs/ADR-006-sqlite-log-router-separation.md)
- [Observability & Logging](observability-and-logging.md)
- [Queues & Celery Topology](queues-and-celery-topology.md)
