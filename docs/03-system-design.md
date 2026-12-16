# System Design

## 1. Assumptions and Open Questions

| Assessment question | Working assumption to confirm with the client |
|---|---|
| Q01. How many edits should we expect? | Plan for 40 edits/second at peak and 4 edits/second in a quiet hour across both systems, split equally by origin. Use peak traffic during the outage and catch-up until measured rates are available. |
| Q02. What does a webhook contain? | Assume it contains only edited fields. An omitted field stays unchanged. If Salesforce sends the full record, confirm how to identify which fields were edited. |
| Q03. Can we recover changes missed during six hours offline? | Full recovery assumes access to each missed edit, its actor and its time through the end of catch-up. If Salesforce returns only current values, intermediate edits cannot be reconstructed. |
| Q04. What happens when two portal users edit the same field? | Provisionally, the later accepted save wins. Both users see that value on refresh, Salesforce receives it if needed, and both edits remain in history. Confirm any field ownership or tie rule. |
| Q05. What establishes edit order? | Use the portal server's `savedAt` time and the signed-in user for portal saves. Salesforce supplies `occurredAt` and `changedBy`. Confirm whether the clocks are close enough to compare edits across systems. |

Two further questions affect correctness. Are the five million existing records already matched (Q06)? Does Salesforce preserve the event ID on redelivery and let us recognize a webhook caused by our own update (Q07)? We provisionally assume both capabilities.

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

The portal runs one Node.js application written in TypeScript. Request handling and background sync run inside that application. Both use the same PostgreSQL database.

```mermaid
flowchart LR
    subgraph Portal["Tequity portal"]
        UI["React frontend"] -->|HTTPS requests| API
        subgraph Backend["Node.js backend · TypeScript"]
            API["Portal API and webhook handler"]
            Sync["Background sync"]
        end
        API -->|Save records, history and outgoing edits| DB[("PostgreSQL")]
        Sync -->|Poll outbox every second when idle| DB
        Sync -->|Record delivery outcome| DB
    end
    SF["Salesforce"] -->|HTTPS webhook| API
    Sync -->|HTTPS REST API| SF
```

**Salesforce to portal.** Sales changes a phone number. Salesforce sends a webhook to the backend, which validates the event and updates the matching contact's phone in PostgreSQL. The frontend reads the updated contact through the backend.

**Portal to Salesforce.** Finance changes the same contact's city to Noida. React sends the contact ID and the new city. The backend saves the city, its history and a pending outbox entry in one PostgreSQL transaction. After commit, the user sees the saved city in the portal. Background sync sends only the city change to Salesforce and records the outcome.

For creates, send the fields required to create the record and link a contact to its customer. For updates, an omitted field stays unchanged.

**Restart behavior.** If the backend stops after commit and before sending, the outbox entry survives. After restart, background sync can find it again. If Salesforce already accepted the write but the backend stopped before recording success, a repeat attempt could duplicate the effect. Safe retries remain an open design question. See [decision 03](06-design-decisions.md#03-keep-pending-salesforce-writes-in-a-separate-outbox).

### 2.3 Component Responsibilities

### 2.4 Network Boundaries

## 3. Subproblem Breakdown and Build Order

## 4. Data Storage

## 5. Inbound Synchronization

## 6. Outbound Synchronization

### 6.1 Finding pending work

The Node.js backend checks the PostgreSQL outbox at startup and **every second while idle**. A single polling loop reads a bounded batch of ready entries through an index. This includes earlier attempts whose retry time has arrived, even if nobody has saved another record.

While ready work remains, the loop fetches more as sending capacity becomes available. It waits when Salesforce asks us to slow down or all sending capacity is in use. A timer tick cannot start a second polling loop in the same process.

An edit saved just after an idle check normally waits up to about one second for discovery. The 30-second target also includes time waiting behind other edits, making the API call and becoming visible in Salesforce. Polling adds idle database reads in exchange for simple restart and retry handling. See [decision 04](06-design-decisions.md#04-poll-the-outbox-every-second-while-idle).

## 7. Conflict Resolution

## 8. Duplicate and Out-of-Order Events

## 9. Synchronization Loop Prevention

## 10. Outage and Recovery Calculations

## 11. Monitoring and Alerting

## 12. Out of Scope
