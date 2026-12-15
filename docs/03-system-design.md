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

### 2.3 Component Responsibilities

### 2.4 Network Boundaries

## 3. Subproblem Breakdown and Build Order

## 4. Data Storage

## 5. Inbound Synchronization

## 6. Outbound Synchronization

## 7. Conflict Resolution

## 8. Duplicate and Out-of-Order Events

## 9. Synchronization Loop Prevention

## 10. Outage and Recovery Calculations

## 11. Monitoring and Alerting

## 12. Out of Scope
