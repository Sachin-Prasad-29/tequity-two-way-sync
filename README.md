# Tequity two-way sync

This repository documents a design for keeping customer and contact records in sync between Salesforce and the Tequity portal. It covers how edits from both teams reach the other system, how conflicting changes are resolved, and how edit history is preserved during outages.

Start with the [system design](docs/03-system-design.md) or use the [ten-minute walkthrough](docs/07-walkthrough.md) for a quick overview.

## Folder guide

| Folder | Contents |
|---|---|
| [reference/](reference/) | The original Round 1 problem statement in HTML. |
| [docs/](docs/README.md) | Seven numbered documents covering requirements, assumptions, architecture, the data model, API contracts, design decisions and the walkthrough. |
| `ai-chat-history/` | Reserved for the complete, unedited AI conversations used during the assessment. |
