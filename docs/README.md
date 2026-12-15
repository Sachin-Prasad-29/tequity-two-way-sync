# Sync assessment documentation

| Document | What belongs here |
|---|---|
| [01 Requirements](01-requirements.md) | Business problem, functional and non-functional requirements, production scale, constraints and scope exclusions. |
| [02 Assumptions and questions](02-assumptions-and-questions.md) | Questions for the client, missing technical information, working assumptions, reasoning and impact if an assumption is incorrect. |
| [03 System design](03-system-design.md) | High-level and detailed design, architecture diagram, inbound and outbound sequence diagrams, event workflow, conflict rules, retries, rate limiting, outage recovery arithmetic and monitoring thresholds. |
| [04 Data model](04-data-model.md) | PostgreSQL ER diagram, table definitions, relationships, constraints, indexes and transaction boundaries. |
| [05 API contracts](05-api-contracts.md) | Communication interfaces, inbound webhooks, portal saves and Salesforce record API calls. Include request and response examples, validation, status codes and error handling. |
| [06 Design decisions](06-design-decisions.md) | Architecture decision records covering the choice made, alternatives considered, reasons for accepting or rejecting each approach and trade-offs. |
| [07 Walkthrough](07-walkthrough.md) | Ten-minute presentation plan covering assumptions, open questions, the architecture diagram, sync rules and recovery arithmetic. |
