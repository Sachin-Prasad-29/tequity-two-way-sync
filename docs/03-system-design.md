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

Each instance of the Node.js application handles portal requests and background sync. All instances share PostgreSQL for durable work and Redis for the Salesforce request budget.

```mermaid
flowchart LR
    subgraph Portal["Tequity portal"]
        UI["React frontend"] -->|HTTPS requests| API
        subgraph Backend["Node.js backend · TypeScript · one or more instances"]
            API["Portal API and webhook handler"]
            Sync["Background sync · one active send per record"]
        end
        API -->|Save records, history and outgoing edits| DB[("PostgreSQL")]
        Sync -->|Poll outbox every second when idle| DB
        Sync -->|Record delivery outcome| DB
        Sync <-->|Request permit or wait| Limit[("Redis · shared rate limit")]
    end
    SF["Salesforce"] -->|HTTPS webhook| API
    Sync -->|HTTPS REST API| SF
```

**Salesforce to portal.** Sales changes a phone number. Salesforce sends a webhook to the backend, which validates the event and updates the matching contact's phone in PostgreSQL. The frontend reads the updated contact through the backend.

**Portal to Salesforce.** Finance changes the same contact's city to Noida. React sends the contact ID and the new city. The backend saves the city, its history and a pending outbox entry in one PostgreSQL transaction. After commit, the user sees the saved city in the portal. Background sync sends only the city change to Salesforce and records the outcome.

For creates, send the fields required to create the record and link a contact to its customer. For updates, an omitted field stays unchanged.

**Restart behavior.** Pending edits survive in PostgreSQL. If a send may already have reached Salesforce, the backend checks its outcome before trying again. Section 6.3 covers lost replies.

### 2.3 Component Responsibilities

| Component | Responsibility |
|---|---|
| React frontend | Send the fields the user edited and reuse the save ID when retrying. |
| Node.js backend | Validate saves and webhooks, claim ready edits and request a permit before every Salesforce call. |
| PostgreSQL | Keep records, history, receipts, pending work and per-record leases across restarts. |
| Redis | Coordinate one rolling request window and any Salesforce cooldown across all senders. |
| Salesforce | Accept record requests and send change notifications to the portal. |

### 2.4 Network Boundaries

## 3. Subproblem Breakdown and Build Order

## 4. Data Storage

PostgreSQL commits the receipt, field history, current values and any required outbox entry together. Customers and contacts hold the current values. One append-only `edit_history` table also tells us which edit won each field. The [data model](04-data-model.md) describes the lookup index.

## 5. Inbound Synchronization

After validation, insert the Salesforce event ID into the receipt table. Only the transaction that inserts it applies the change and records history. Acknowledge after commit. If processing fails, rollback releases the ID so a redelivery can try again. Section 8 covers duplicate requests.

## 6. Outbound Synchronization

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

## 7. Conflict Resolution

**Last write wins per field.** Two edits compete only when they touch the same field on the same record. Use the portal's server-generated `savedAt` or Salesforce's `occurredAt` in UTC. Delivery time never decides the winner.

1. After checking for duplicates and returning writes, lock the customer or contact row in a short PostgreSQL transaction. All writers take this lock before comparing edits. Assign portal save time and sequence under the lock.
2. Append one history row per changed field, including the actor and original value submitted. For each touched field, read the highest-ranked edit from the [history index](04-data-model.md#field-history-and-winner-lookup). Apply its value to the business row. Omitted fields stay untouched.
3. Commit the local effects together. For a portal edit, enqueue only fields that won at save time. If the copies still disagree after a Salesforce edit, verify the remote state and send the winning values where needed. A corrective write references the original edit and creates no new user history.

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

Use the outgoing edit reference assumed in Q07 to match a returning webhook to our own write, even if it arrives before the API response. Acknowledge the confirmed echo without creating another user edit or outbound send. Process any independently identified Salesforce edits normally.

## 10. Outage and Recovery Calculations

## 11. Monitoring and Alerting

## 12. Out of Scope
