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

**Cost and limits.** The outbox adds writes, indexes and cleanup. A crash after Salesforce accepts a request can still cause a repeated attempt. We need to decide how to discover pending work, retry safely and keep older sends from overwriting newer edits.
