# Design decisions

## 01. Send only edited business fields on updates

**Agreed.** The React form tracks what the user changed compared with the values they originally opened. The backend validates those fields and applies them to the identified record. Record IDs and other request metadata still travel with the edit.

**Alternative considered.** Sending the full form is simpler for the caller, but an old phone number on a finance user's screen could overwrite a salesperson's correction during a city update.

**Trade-off.** The caller must distinguish an untouched field from one the user deliberately cleared. For inbound Salesforce webhooks, the availability of changed fields remains an [assumption under Q02](02-assumptions-and-questions.md).

## 02. Start with one portal backend and direct Salesforce calls

**Initial design.** We use a React frontend, one Node.js backend written in TypeScript and PostgreSQL. Decision 03 moves the Salesforce call out of the portal save request while keeping both sync directions in the same backend.

**Reason for revisiting.** Waiting for Salesforce during a save exposes the user to Salesforce latency. A successful database write followed by a crash can also leave an unsent edit with no record of the pending work.

**When to revisit.** For each proposed component, identify the failure or measurable limit it addresses, compare the simplest alternative using the current system, and decide whether the new failure modes and operating cost are acceptable.

## 03. Keep pending Salesforce writes in a separate outbox

**Decision.** For each accepted portal edit that needs synchronization, commit the business change, field history and outgoing work together in PostgreSQL. Background logic within the existing backend sends the change after commit. A successful portal save confirms local persistence. Salesforce delivery can still be pending.

**Why separate tables?** History answers who changed each value and when. The outbox answers what still needs delivery. A retry updates delivery information without modifying the audit trail. Completed entries can be cleaned up independently once the agreed retention period has passed and any identifiers needed to recognize returning writes remain available. Keep unresolved entries until their outcome is known.

**Alternatives considered**

- Reversing the two writes moves the failure gap to PostgreSQL. Keeping a database transaction open during the call also holds locks while waiting and cannot undo a successful Salesforce request.
- A single pending flag on a contact can hide a second edit if the first send completes after the second save.
- Reusing the history table saves a table, but couples audit retention to retry updates and cleanup. One save can also change several fields, creating several history entries for a single outgoing request.

**Cost and limits.** The outbox adds writes, indexes and cleanup. A crash after Salesforce accepts a request can still cause a repeated attempt. Decisions 04, 06 and 07 cover discovery, ordering and safe retries.

## 04. Poll the outbox every second while idle

**Decision.** Start with one polling loop in the Node.js backend. Check for ready work on startup and once per second when idle. While a backlog exists, fetch more as capacity allows so the polling interval does not limit catch-up to one batch per second.

**Reason.** The same indexed lookup finds new edits, pending work after a restart and retries that become due during a quiet period. One second of normal discovery delay leaves most of the 30-second budget for delivery. We still need to verify end-to-end latency under load.

**Alternatives considered**

- PostgreSQL `LISTEN/NOTIFY` can wake the sender sooner. A disconnected listener can miss a signal, and the passage of a retry deadline alone generates no notification. The backend would need reconnect checks and a retry timer.
- Combining notifications with periodic polling keeps the recovery check and usually reduces discovery delay. It also adds a listening connection, reconnection logic and coordination between two ways of waking the sender.

**Trade-off.** Each idle polling loop adds roughly one database query per second, even with an empty outbox. Revisit the interval or the hybrid option if measured discovery delays threaten the deadline or idle queries impose significant database load.

## 05. Send each eligible edit in order and defer event coalescing

**Decision.** Send each eligible outbound edit separately in order for its record. If three accepted city changes to Delhi, Mumbai and Pune are all eligible, send them in that order even when one poll finds all three. Keep every accepted edit in history. Conflict resolution determines which changes remain eligible for delivery.

**Reason.** Combining pending edits into fewer requests could skip intermediate changes that Salesforce workflows rely on. The client has yet to confirm whether that is acceptable. Combining edits would also require tracking partially replaced changes. For example, if one save changes the phone and city and the next changes only the city, the first phone change still needs delivery.

**Trade-off.** Separate sends use more calls when a record changes repeatedly. At the assumed peak of 20 portal edits per second, one call per edit uses 20 of the 100 requests per second before retries and other traffic. Size outage recovery assuming every eligible edit needs its own call.

**When to revisit.** Consider combining pending field changes if repeated edits measurably delay delivery or recovery and the client confirms which fields can skip intermediate values in Salesforce.

## 06. Process independent records concurrently and lease each claim

**Decision.** Use PostgreSQL to claim the earliest unresolved send per record. Start with ten concurrent calls, a five-second HTTP timeout and a 15-second lease. Use a fresh token per claim and a stable operation ID across retries. Tune these settings against observed latency.

**Reason.** At an assumed 200 ms per request, one sequential sender handles about five calls per second against 20 incoming portal edits per second. Independent records can proceed in parallel. Row locks alone would allow two different edits to the same record to race. An in-memory lock cannot coordinate a restart or multiple backend instances.

**Cost.** One uncertain send delays that record's later edits. Expiry lets another processor investigate the attempt. It cannot cancel a request already sent. All processors must share the Salesforce rate limit before we scale beyond one sender process.

## 07. Identify each edit and verify uncertain Salesforce writes

**Decision.** Commit the request or event receipt with its local effects. Use a unique portal record ID to recover a lost create response, and verify individual updates by their outgoing reference. Pause unresolved writes for review. See [API contracts](05-api-contracts.md).

**Reason.** Repeating a create can duplicate a contact. Repeating an upsert can update a record that someone has since edited. A local lease token protects PostgreSQL state but cannot prove what Salesforce accepted. An identical city value also cannot identify the author.

**Cost.** Verification uses Salesforce calls and depends on Q07 and Q08. If the evidence is unavailable, a blocked record can miss the 30-second target. This design makes that failure visible and preserves the edit for recovery.

## 08. Share the Salesforce rate limit through Redis

**Decision.** Every sender asks the same Redis primary for one permit per Salesforce request. An atomic sliding window starts at 80 permits per second, leaving 20 requests/second of headroom below the hard cap. A shared cooldown propagates throttling to all instances. See [outbound rate limiting](03-system-design.md#64-shared-salesforce-rate-limit).

**Reason.** Three independent limits of 80 could allow 240 requests in a second. Dividing a quota between instances wastes idle capacity and requires reallocation when instances join or leave. PostgreSQL could coordinate permits, but it would add contention on the same database that handles portal saves and outbox claims. Redis keeps this short-lived coordination separate.

**Trade-off.** Each call adds a Redis round trip. Redis failure can delay sync beyond 30 seconds. Keep limiter keys protected from eviction, pause outbound sends when the limiter is unavailable and retain pending edits in PostgreSQL. A fallback to independent local counters would multiply the quota during an outage.

**Operating assumption.** Redis grants permits atomically on one primary. Replication may lose recent permits during failover, so recovery requires a coordinated pause before traffic resumes. Monitor actual dispatch times because a permit can precede the HTTP call. Verify the rolling limit during concurrent sends, retries and failover before relying on it in production.

## 09. Resolve each field from indexed edit history

**Decision.** Apply last write wins independently to each changed field. Use one append-only `edit_history` table for the audit trail and winner lookup. Keep current values on the customer or contact. The outbox continues to track delivery separately.

**Reason.** One late webhook can contain a stale phone number and a valid city change. A record-wide timestamp would discard the city. An indexed lookup can explain the current value using the same edits we already retain, including edits that lost.

**Alternatives.** A separate field-state table or JSONB metadata could speed up reads but would duplicate ordering information and require another update on every winning change. Revisit if measured history lookups become a bottleneck.

**Trade-off.** Each changed field adds an indexed read and history index maintenance. Concurrent saves to the same record briefly wait for each other. Source clock accuracy affects the winner, and the client still needs to confirm the equal-time preference in [section 7](03-system-design.md#7-conflict-resolution).

## 10. Confirm echoes one field at a time

**Decision.** Keep the exact field set sent with each operation. Use verified origin information to match the operation, target and field before acknowledging an echo. Apply independent changes in the same webhook normally.

**Why.** An integration user can return our city and a separate automated owner change together. Discarding the whole message loses the owner change. Matching by value alone can erase evidence of a genuine edit. A returning operation may also have a fresh event ID.

**Trade-off.** Keep correlation evidence through the provider's replay period and verify ambiguous events. Complete attribution depends on Q07. If the client cannot provide that evidence, the affected event may need review.

## 11. Keep unresolved work in PostgreSQL and pause repeated failures

**Decision.** Use the existing outbox for due retries, uncertain outcomes and blocked records. Keep an error code and retry time. Separate a confirmed rejection from an unknown outcome. Only release a blocked record after an explicit resolution. Use Redis to coordinate one circuit breaker and recovery probe across instances.

**Why.** Immediate retries during an outage consume the request budget. A separate dead-letter broker adds another place to query and recover records. The outbox already controls which edit can run next.

**Trade-off.** A persistent failure holds up subsequent edits to that record. A shared pause can briefly delay healthy requests. Apply it only to availability failures and keep per-record validation problems isolated. The retry timing and breaker thresholds are initial settings in [section 6.5](03-system-design.md#65-retries-and-prolonged-outages).

## 12. Resolve customer identity before applying a contact

**Decision.** Use stable local IDs and verified Salesforce mappings. Persist a validated inbound contact as a deferred receipt when its parent is missing. Resume it after the parent commits. Hold an outbound contact create until the Salesforce customer ID is available.

**Why.** Matching on email can attach a contact to the wrong person. Creating a placeholder customer can introduce a second record when the real customer arrives.

**Trade-off.** A delayed parent delays its contacts. Index deferred receipts by missing ID, preserve original event times and surface unresolved dependencies through the blocked-work alert.

## 13. Replay from a durable cursor and check for silent gaps

**Decision.** Run incremental reconciliation every 15 minutes and on recovery. Reuse the inbound rules with original event IDs. A checkpoint advances only after each page has durable outcomes. Require a bounded replay before sending stale work when the affected records are unknown.

**Why.** Scanning five million current records is expensive and loses evidence of intermediate values. A replayable feed can restore both values and history. The checkpoint makes restarting a page safe.

**Trade-off.** Reads share the request budget. Feed retention, original edit IDs and per-field evidence require confirmation. The 15-minute check catches silent gaps later than the healthy deadline. Measure the 30-second target independently.

## 14. Plan recovery under live load and measure the backlog

**Decision.** Use two instances with ten slots each for the recovery estimate. Budget 20 live writes, five history reads and five retries or verification calls per second. Lend spare capacity to eligible work within the shared ceiling. Monitor age, backlog and blocked work as described in [section 11](03-system-design.md#11-monitoring-and-alerting).

**Why.** Sizing from the 100 requests/s ceiling alone assumes all calls succeed immediately and ignores users working during recovery. Backlog count alone can also miss a single stranded contact.

**Trade-off.** Average request time cannot guarantee worst-case visibility. Before rollout, exercise slow webhooks, concentrated edits to one record, cold version lookups and Redis failover. Recalculate using measured effective rates.
