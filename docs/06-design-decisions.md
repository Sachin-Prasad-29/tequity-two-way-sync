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

**Cost and limits.** The outbox adds writes, indexes and cleanup. A crash after Salesforce accepts a request can still cause a repeated attempt. Decision 04 covers work discovery. Safe retries and ordering remain open.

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
