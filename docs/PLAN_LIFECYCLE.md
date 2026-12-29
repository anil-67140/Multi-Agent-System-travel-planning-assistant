# Plan lifecycle

[← Back to README](../README.md)

## Statuses

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running
    running --> awaiting_approval
    running --> needs_clarification
    running --> blocked
    running --> failed
    awaiting_approval --> running: decision
    running --> completed
    needs_clarification --> queued: answer
    failed --> queued: retry
    awaiting_approval --> queued: edit or pick alternative
    completed --> [*]
```

## Approval

```mermaid
sequenceDiagram
    actor T as Traveller
    participant A as API
    participant D as Database
    participant W as Worker
    participant G as Workflow

    T->>A: Decision with version and Idempotency-Key
    A->>D: Check owner, status and latest version
    A->>D: Save approval, set running
    A->>W: Queue resume job
    A-->>T: 202 Accepted
    W->>G: Resume if still waiting
    G-->>W: Completed or revised itinerary
    W->>D: Save result
```

An old version returns `409`. Repeating the same key and decision does not resume the workflow twice.
