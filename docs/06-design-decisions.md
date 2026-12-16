# Design decisions

## 01. Send only edited business fields on updates

**Agreed.** The React form tracks what the user changed compared with the values they originally opened. The backend validates those fields and applies them to the identified record. Record IDs and other request metadata still travel with the edit.

**Alternative considered.** Sending the full form is simpler for the caller, but an old phone number on a finance user's screen could overwrite a salesperson's correction during a city update.

**Trade-off.** The caller must distinguish an untouched field from one the user deliberately cleared. For inbound Salesforce webhooks, the availability of changed fields remains an [assumption under Q02](02-assumptions-and-questions.md).

## 02. Start with one portal backend and direct Salesforce calls

**Baseline for discussion.** We model the portal with a React frontend, a Node.js backend written in TypeScript and PostgreSQL. The backend handles both sync directions. A direct call lets us trace one edit across the systems with a single backend to operate.

**Trade-off.** Waiting for Salesforce during a save exposes the user to Salesforce latency. A successful database write followed by a crash can also leave an unsent edit. This gap is acceptable for illustrating the flow and must be resolved to meet the restart requirement.

**When to revisit.** For each proposed component, identify the failure or measurable limit it addresses, compare the simplest alternative using the current system, and decide whether the new failure modes and operating cost are acceptable.
