# System Design

## 1. Assumptions and Open Questions

| Assessment question | Working assumption to confirm with the client |
|---|---|
| Q01. How many edits should we expect? | Plan for 40 edits/second at peak and 4 edits/second in a quiet hour across both systems, split equally by origin. Use peak traffic during the outage and catch-up until measured rates are available. |
| Q02. What does a webhook contain? | Assume it contains only edited fields. An omitted field stays unchanged. If Salesforce sends the full record, confirm how to identify which fields were edited. |
| Q03. Can we recover changes missed during six hours offline? | Full recovery assumes access to each missed edit, its actor and its time through the end of catch-up. If Salesforce returns only current values, intermediate edits cannot be reconstructed. |
| Q04. What happens when two portal users edit the same field? | The later accepted save wins. Both users see it on refresh. Send eligible changes in order and keep both in history. Confirm the cross-system tie preference in section 7. |
| Q05. What establishes edit order? | Use the portal server's `savedAt` time and the signed-in user for portal saves. Salesforce supplies `occurredAt` and `changedBy`. Confirm whether the clocks are close enough to compare edits across systems. |

Confirm that existing records are matched at a known starting point (Q06), redeliveries retain their event IDs and returning writes can be traced (Q07). Safe recovery after a lost reply also depends on unique portal IDs in Salesforce and evidence of which writes succeeded (Q08).

“Billing city” refers to the contact's city. For the reasoning and impact of each assumption, see [Assumptions and questions](02-assumptions-and-questions.md).

## 2. Systems and Communication

### 2.1 System Context Diagram

```mermaid
flowchart LR
    Sales[Sales user] -->|Creates and updates records in| SF[Salesforce]
    SF -->|Sends change notifications via HTTPS webhooks| Portal[Tequity portal]
    Portal -->|Creates or updates records via HTTPS REST API| SF
    PortalUser["Portal user (Finance or Customer Success)"] -->|Creates and updates records in| Portal
```

### 2.2 High-Level Architecture

One Node.js service owns both directions. The API and background tasks share code and a deployment. PostgreSQL carries work across requests, restarts and instances. Redis coordinates the shared Salesforce budget.

```mermaid
flowchart LR
    UI["React portal"] -->|HTTPS| API
    subgraph Tequity["Tequity private network"]
        subgraph Node["Node.js and TypeScript · replicated service"]
            API["Portal API"] --> Rules["Field and history rules"]
            Hook["Webhook endpoint"] --> Rules
            Sync["Outbox sender"] --> Client["Salesforce client"]
            Replay["Recovery and reconciliation"] --> Rules
            Replay --> Client
        end
        Rules -->|Commit changes| DB[(PostgreSQL)]
        Sync <-->|Claims and outcomes| DB
        Replay <-->|Checkpoints| DB
        Client <-->|Permits and cooldown| Redis[(Redis)]
    end
    SF["Salesforce"] -->|HTTPS webhook| Hook
    Client -->|HTTPS REST| SF
```

### 2.3 Component Responsibilities

| Component | Responsibility |
|---|---|
| React portal | Submit changed fields and reuse a request ID when retrying a save. |
| Portal API and webhook endpoint | Authenticate the caller, validate inputs and identify the original edit. |
| Shared field rules | Resolve links, identify echoes, compare edits and preserve field history. |
| Background tasks | Deliver pending changes, verify uncertain outcomes and replay missing edits. |
| Salesforce client | Apply the shared cap, handle throttling and classify responses. |
| PostgreSQL and Redis | PostgreSQL owns business data and durable work. Redis coordinates permits and temporary pauses across senders. |
| Salesforce | Own the CRM copy, accept record requests and notify the portal of changes. Historical replay depends on Q03. |

### 2.4 Network Boundaries

The browser calls the portal API. Salesforce posts to the public webhook endpoint. Only the backend calls Salesforce using the client's OAuth credentials. All three paths use HTTPS. Authenticate the sender before trusting any actor, timestamp or operation reference. Keep PostgreSQL and Redis private and exclude customer payloads and credentials from logs. See [API contracts](05-api-contracts.md).

## 3. Subproblem Breakdown and Build Order

| Order | Risk and dependency | Check before building further |
|---|---|---|
| 1 | Missing source evidence can make the history guarantee impossible. | Verify Q03, Q07 and Q08 with example events and replies. |
| 2 | Incorrect identity can attach edits to the wrong person. | Match both IDs and handle a contact arriving first. |
| 3 | A stale form can lose another user's edit. | Preserve both fields and both actors, then test a tied timestamp. |
| 4 | Redelivery and echoes can invent edits. | Repeat an event and process a mixed echo once. |
| 5 | A crash can strand a saved edit. | Commit history and outgoing work atomically. Restart before sending. |
| 6 | Parallel attempts can overtake one another. | Delay one record while another proceeds. Expire a claim safely. |
| 7 | Replicas can exceed a shared quota. | Count every attempt across all senders in rolling windows. |
| 8 | A timeout can hide a successful write. | Verify the original outcome before retrying. Exercise throttling and prolonged failure. |
| 9 | Recovery can overwrite newer changes. | Replay missed events, recheck pending fields and measure backlog drain. |
| 10 | Healthy processes can hide stale records. | Verify visibility and exercise all three alerts in section 11. |

## 4. Data Storage

Customers and contacts hold current values and their Salesforce IDs. One indexed edit history supplies the winner for each field. Portal and webhook receipts protect against repeats. The outbox preserves pending work and the checkpoint records replay progress. See the [seven-table model](04-data-model.md).

## 5. Inbound Synchronization

```mermaid
sequenceDiagram
    participant SF as Salesforce
    participant API as Webhook handler
    participant DB as PostgreSQL
    SF->>API: Contact phone edited
    API->>API: Authenticate and validate
    API->>DB: Begin and claim event ID
    alt Identical receipt already committed
        DB-->>API: Previous outcome
        API-->>SF: Return previous acknowledgement
    else Customer or record mapping missing
        API->>DB: Commit validated event as deferred
        API-->>SF: 202 Accepted
    else Ready
        API->>DB: Lock record and separate echoes from new edits
        API->>DB: Commit receipt, history and winning fields
        API-->>SF: 200 OK
    end
```

On create, match the Salesforce ID or the verified portal reference before inserting. For an unknown update, retrieve the missing create or replay its history. A deferred receipt holds the validated event and the missing ID. The background task resumes it once the link exists, using the same receipt. A redelivery alone never marks it applied. Roll back on a failed transaction and return a retryable error.

## 6. Outbound Synchronization

```mermaid
sequenceDiagram
    actor F as Finance user
    participant A as Portal API
    participant DB as PostgreSQL
    participant B as Background sender
    participant R as Redis
    participant SF as Salesforce
    F->>A: Save city Noida with request ID
    A->>DB: Commit receipt, field edits, winner and outbox
    A-->>F: Saved locally
    B->>DB: Claim earliest eligible send for contact
    B->>R: Request one permit
    alt Allowed
        B->>DB: Recheck fields and lease, record attempt
        B->>SF: Conditional PATCH for city only
        SF-->>B: 204 No Content
        B->>DB: Complete with current lease token
    else Wait
        B->>DB: Release unsent claim and set next attempt
    end
```

For a new contact, resolve its customer's Salesforce ID first. A save can succeed locally while its Salesforce create is pending. Hold subsequent updates behind that create until its ID mapping commits.

### 6.1 Finding pending work

The Node.js backend checks the PostgreSQL outbox at startup and **every second while idle**. A single polling loop reads a bounded batch of ready entries through an index. This includes earlier attempts whose retry time has arrived, even if nobody has saved another record.

While ready work remains, the loop fetches more as sending capacity becomes available. It waits when Salesforce asks us to slow down or all sending capacity is in use. A timer tick cannot start a second polling loop in the same process.

An edit saved just after an idle check normally waits up to about one second for discovery. The 30-second target also includes time waiting behind other edits, making the API call and becoming visible in Salesforce. Polling adds idle database reads in exchange for simple restart and retry handling. See [decision 04](06-design-decisions.md#04-poll-the-outbox-every-second-while-idle).

### 6.2 Record ordering and concurrency

Assign each outbound edit a sequence number under a lock on its portal record during the save. This orders sends for that record. Field conflict decisions across systems use separate rules.

1. Start with ten concurrent requests per instance across independent records and one active send per record across all instances. A contact create waits for its customer's Salesforce ID.
2. In a short PostgreSQL transaction, claim only the earliest unresolved entry for each record. Skip locked candidates, but always check for earlier unresolved entries, including retries waiting for their due time. Claim only as many as there are free slots.
3. Give each claim a fresh ownership token and a 15-second lease. Once ready to send, request a Redis permit as described in section 6.4. With a permit, check ownership and eligibility, record that transmission may start and commit before dispatch. Discard a permit if the sender stalls or loses its lease.
4. Use a five-second request timeout. Only the current lease owner can record the result. On success, commit the Salesforce ID mapping if needed and complete the entry together. A confirmed temporary rejection gets a retry time. A permanent rejection blocks that record for correction.

The concurrency, timeout and lease values are starting settings. A delayed edit for contact 101 holds back later edits to 101 while contact 102 can continue.

### 6.3 Lost replies and expired leases

An expired claim with no recorded send attempt is safe to reclaim. If transmission may have started, take a fresh lease for verification. A timeout or lease expiry alone cannot establish whether Salesforce applied a write.

```mermaid
sequenceDiagram
    participant B as Background sync
    participant DB as PostgreSQL
    participant SF as Salesforce
    B->>DB: Record attempt for contact 101
    B->>SF: Create with unique portal ID 101
    SF--xB: Reply lost after creation
    B->>DB: Keep later edits to 101 waiting
    B->>SF: Look up contact by portal ID 101
    alt Matching record found
        SF-->>B: Salesforce record ID
        B->>DB: Link IDs and complete the original entry
    else Confirmed absent and uniqueness enforced
        B->>SF: Retry create with the same portal ID
    else Outcome cannot be verified
        B->>DB: Retain entry for review
    end
```

For an uncertain update, check for confirmation of that specific edit. If it succeeded, complete it. If Salesforce confirms it failed without applying the change, recheck eligibility before retrying. If the outcome stays uncertain, block the record for review. Matching field values alone cannot establish who made the change. See the [API rules](05-api-contracts.md).

### 6.4 Shared Salesforce rate limit

All instances share a starting budget of **80 permits per rolling second** against the 100 requests/second cap. Every create, update, retry, verification and recovery call needs a fresh permit. Incoming webhooks consume none. Ten concurrent calls per instance limit local work. Adding instances never increases the shared budget.

1. A short Redis Lua script uses Redis server time and one sorted set for the Salesforce quota. It checks the shared cooldown, removes permits at least one second old and counts those remaining. Checking and granting happen atomically, so two senders cannot both take the last slot.
2. Below the limit, record a unique attempt ID with its timestamp and grant one immediate send. Each retry uses a new attempt ID for counting while retaining the same logical edit ID. Never reserve batches or refund failed calls.
3. At capacity, return the wait until the oldest permit expires. On a Salesforce throttle, extend the shared cooldown using the requested delay or a backed-off retry time. Honor any lower rate Salesforce specifies. Defer unsent work in PostgreSQL and release its claim so waiting consumes no sending slot.
4. If Redis is unreachable or its answer is uncertain, pause new outbound requests. Portal saves and inbound webhooks can continue. After rate state loss or failover, stop all senders for a full window after the last possible dispatch and honor any outstanding Salesforce cooldown before reopening. If the cooldown is unknown, keep sends paused until it can be verified.

For example, after one instance uses 50 permits and another uses 30 within the same second, a third must wait for a permit to expire. See [decision 08](06-design-decisions.md#08-share-the-salesforce-rate-limit-through-redis).

### 6.5 Retries and prolonged outages

```mermaid
sequenceDiagram
    participant B as Sender
    participant SF as Salesforce
    participant DB as PostgreSQL
    participant R as Redis
    B->>SF: Send with permit
    alt Confirmed temporary rejection
        B->>DB: RETRY_WAIT with next attempt time
    else Throttled
        B->>R: Extend shared cooldown
        B->>DB: RETRY_WAIT until allowed
    else Outcome unknown
        B->>DB: RECOVERY and verify before replay
    else Permanent validation error
        B->>DB: BLOCKED with reason
    end
```

For a confirmed temporary failure, use delays of 1, 2, 4, 8, 16, 32 and then 60 seconds. Randomize each delay between half and all of its value. Respect longer provider delays. Keep trying recoverable work. Invalid records wait for correction and explicit release. Other records continue.

After five consecutive availability failures, one shared Redis circuit breaker pauses outbound calls for 30 seconds. Exactly one sender may probe with a permitted read after the pause. Success reopens traffic. Failure doubles the pause up to five minutes. A probe lease allows takeover if its owner stops. Exclude record validation errors from this count. Keep any longer throttle deadline in force.

## 7. Conflict Resolution

**Last write wins per field.** Two edits compete only when they touch the same field on the same record. Use the portal's server-generated `savedAt` or Salesforce's `occurredAt` in UTC. Delivery time never decides the winner.

1. After checking for duplicates and returning writes, lock the customer or contact row in a short PostgreSQL transaction. All writers take this lock before comparing edits. Assign portal save time and sequence under the lock.
2. Append one history row per changed field, including the actor and original value submitted. For each touched field, read the highest-ranked edit from the [history index](04-data-model.md#field-history-and-winner-lookup). Apply its value to the business row. Omitted fields stay untouched.
3. Commit the local effects together. For a portal edit, enqueue only fields that won at save time. If the copies still disagree after a Salesforce edit, verify the remote state and send the winning values where needed. A corrective write references the original edit and creates no new user history.

```mermaid
sequenceDiagram
    participant P as Portal
    participant DB as PostgreSQL
    participant SF as Salesforce
    P->>DB: Save city Delhi and queue write at 10:00:01
    SF->>P: User set city Mumbai at 10:00:05
    P->>DB: Keep both edits and show Mumbai
    P->>DB: Recheck pending Delhi before dispatch
    DB-->>P: Earlier city lost, mark superseded
```

**Equal timestamps.** For two portal saves, the larger per-record save sequence wins. For two Salesforce edits at the same instant, use the greater event ID in byte order as a deterministic fallback. For an exact cross-system tie, provisionally prefer Salesforce (Q04). These fallback rules give a repeatable result. Clock differences or tied timestamps can obscure the actual order.

**Before sending or retrying.** Compare each queued field with the highest-ranked genuine Salesforce edit for that field. Remove a field if that Salesforce edit outranks the queued value. If all fields lose, record the entry as superseded. A later portal save alone leaves earlier eligible sends in order under decision 05. Use the conditional update in the [API contract](05-api-contracts.md) to catch a remote change between checking and writing.

## 8. Duplicate and Out-of-Order Events

**Duplicate requests.** A repeated portal save with the same request ID returns its saved result. A repeated Salesforce event with the same event ID receives a success acknowledgement after the first commit. Both paths produce one set of history entries. Reusing an ID with a different payload is an error. A different event ID with an older edit time still needs a field-level ordering check.

**Out-of-order example.** A delayed Salesforce edit at 10:00:05 contains both phone and city. The two fields have different histories.

| Field | Current winner | Delayed edit | Result |
|---|---|---|---|
| Phone | 222 at 10:00:10 | 111 at 10:00:05 | Keep 222 and record 111 in history. |
| City | Delhi at 10:00:02 | Pune at 10:00:05 | Apply Pune and keep both city edits. |

Receiving the same event again leaves both the current record and the number of history entries unchanged.

## 9. Synchronization Loop Prevention

A portal operation can return under a new Salesforce event ID. Compare its verified origin, mapped record, operation ID and the **actual fields sent** against the retained write evidence. Do this before ranking timestamps, including when the webhook precedes the HTTP reply.

| Returned field | Evidence | Action |
|---|---|---|
| City = Noida | Confirmed echo of our city write | Mark that field confirmed. Preserve the original actor and edit time. |
| Owner = Sales Manager | Independent automation edit in the same webhook | Record its actor and time and apply section 7. |
| City = Noida | Only the value matches | Treat a verified user edit normally. Hold uncertain attribution for verification under Q07. |

Ordinary inbound updates never trigger an automatic send back. Only a verified mismatch schedules a correction. Recheck the current winner before sending it, link the correction to the original edit, and allow one unresolved correction per record and winner. Repeated disagreement after a confirmed correction requires review.

## 10. Outage and Recovery Calculations

### 10.1 Recover both directions

Every 15 minutes, and immediately after reconnecting, read the assumed change feed from the last committed cursor up to a fixed end position. Webhooks continue during replay. Deduplicate by the original event ID. The replay check catches gaps but cannot meet a 30-second deadline for an undelivered webhook.

```mermaid
sequenceDiagram
    participant DB as PostgreSQL
    participant B as Recovery task
    participant SF as Salesforce
    B->>DB: Lease checkpoint and read cursor
    B->>SF: Request recovery end position
    loop Until end position
        B->>SF: Fetch next page with shared permits
        SF-->>B: Original edits and next cursor
        B->>DB: Apply or durably defer each edit
        B->>DB: Advance cursor only after all receipts commit
    end
    B->>DB: Recheck dependencies and winning fields
    B->>SF: Drain eligible writes under shared limit
```

An interrupted page is safe to replay. A checkpoint records durable receipt. Deferred edits still count as outstanding. Hold writes that might overwrite missed edits until the relevant history is checked. When the feed cannot certify individual records early, hold affected writes through the replay. Revalidate the remote version before dispatch. If the cursor expired, record the gap and request an authoritative export. A snapshot alone can restore current values but cannot reconstruct intermediate edits.

### 10.2 Six hours at assumed peak traffic

Assume 20 portal and 20 Salesforce edits per second throughout the outage. Each portal edit needs one write. Two instances with ten slots each and a 200 ms average request time give a theoretical 20 / 0.2 = 100 calls/s. Use the lower operating ceiling of **80 calls/s**. This estimate assumes enough independent records and available capacity in PostgreSQL.

| Calculation | Result |
|---|---|
| Six hours | 6 × 60 × 60 = 21,600 seconds |
| Portal backlog | 20 × 21,600 = 432,000 pending writes |
| Missed Salesforce edits if all outage webhooks are lost | 20 × 21,600 = 432,000 edits |
| Replay with 200 edits/page and 5 pages/s | 432,000 / 200 = 2,160 pages. 2,160 / 5 / 60 = **7.2 minutes** of retrieval |
| Outbound budget under continuing load | 80 − 20 live writes − 5 replay reads − 5 retries and verification = 50 backlog writes/s |
| Outbound drain at that sustained rate | 432,000 / 50 / 60 = **144 minutes** |

These are separate work estimates. For a conservative staged example, hold all outbound traffic for the 432 seconds of retrieval. Another 20 × 432 = 8,640 writes arrive. At 50 net backlog writes/s, the combined estimate is 7.2 + 440,640 / 50 / 60 = **154.08 minutes** after connectivity returns. Lend unused capacity to the backlog whenever safe. New edits to a record still wait behind its older work.

A checkpoint 15 minutes old adds up to 18,000 earlier edits at the assumed inbound rate, or 90 pages and 18 seconds of reads, even when already received. The example excludes that overlap, probe delay, replay processing time beyond retrieval and permanently blocked work. Extra version reads, lower quotas, repeated edits to one record or slower calls increase recovery time. If every write also needs a read, 20 live edits use 40 calls/s and only (80 − 40 − 5 − 5) / 2 = 15 backlog edits/s remain. Measure before promising a recovery time.

## 11. Monitoring and Alerting

Check these three measurements every five seconds. Page the integration on-call engineer at the critical threshold. Trace individual failures by operation and event ID.

| Measurement | Warning | Critical and first action |
|---|---|---|
| Oldest known unsynced edit or observed end-to-end delay, by direction | Over 20 seconds during normal operation | Over 30 seconds. Check source delivery times, sender health and throttle state. |
| Outstanding outbound entries, including leased, delayed and blocked work | Over 600 in normal operation | Over 1,200 and growing for five minutes. Inspect throughput, stuck claims and Redis availability. |
| Age of the oldest blocked edit or unresolved recovery gap | Any blocked entry or gap | Over five minutes. Investigate the dependency or failed operation before releasing it. |

Measure from the original save time to confirmed visibility. A late webhook can reveal a past breach. A missing webhook remains invisible until reconciliation. During a declared outage, report the incident once and track backlog against the calculated recovery rate. Page if catch-up makes no progress for five minutes after restoration. Keep blocked-work alerts active.

## 12. Out of Scope

This assessment excludes deletes, UI development, Salesforce login screens, a second region, load tests against real Salesforce and production deployment. React represents the existing portal. Any optional demo uses a fake CRM. Initial migration depends on Q06. See [acceptance criteria](01-requirements.md#acceptance-criteria) and [design decisions](06-design-decisions.md).
