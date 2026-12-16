# Two-way sync diagrams

The [system design](../docs/03-system-design.md) explains the architecture and recovery rules. The [API contracts](../docs/05-api-contracts.md) include sample requests, responses and error handling.

## High-level architecture

![React, Salesforce, and the Node.js service exchange changes over HTTPS. PostgreSQL stores edits and pending work. Redis shares the rate limit across senders.](01-high-level-architecture.png)

## Inbound sync

![Salesforce sends a phone change to the webhook. The portal validates it and acknowledges the edit after the PostgreSQL transaction commits.](02-inbound-sync.png)

## Outbound sync

![Finance saves Noida in the portal. The backend commits the edit and outbox entry, obtains a Redis permit, and sends the city to Salesforce.](03-outbound-sync.png)

## Network API reference

![HTTP methods, paths and response codes for portal saves, Salesforce webhooks, record writes and verification reads. The history replay interface needs client confirmation.](04-network-api-reference.png)
