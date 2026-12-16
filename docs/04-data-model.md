# Data model

## Identity, ordering and safe retries

| Stored data | Constraint and purpose |
|---|---|
| Customers and contacts | Each has a stable portal ID, a unique Salesforce ID once linked, and an outbound sequence counter. Allocate the next sequence under the record lock in the save transaction. |
| Portal save receipts | Unique on signed-in actor and client request ID. Keep the normalized request fingerprint and original result so a repeated save returns the same record ID. |
| Salesforce webhook receipts | Unique on Salesforce organization and event ID. Keep a fingerprint of the event's content to detect conflicting reuse. |
| Edit history | One entry per edited field per logical edit. Retain the source, edit reference, field, value, actor and time. Keep the outbound correlation reference available after outbox cleanup. |
| Sync outbox | A stable operation ID identifies one outgoing edit across attempts. Enforce uniqueness on object type, portal record ID and sequence number. Store the operation, changed fields, status, next retry time and attempt count. |

**Claiming work.** Index ready rows by next retry time and unresolved rows by object type, record ID and sequence. Use `FOR UPDATE SKIP LOCKED` to claim eligible rows in a short transaction. An earlier unresolved row still blocks its successors even when another processor holds its lock.

**Ownership.** Each claim sets a fresh `lease_token` and `lease_until` using database time. Set `attempt_started_at` under the valid token and commit before sending. A failed ownership check stops the send. Guard completion and retry updates with that same token and unexpired lease. Never clear evidence of an uncertain attempt during takeover. Index active leases by expiry for restart recovery.

**Retention.** Keep receipt IDs through the full retry and replay window. Until that window is confirmed, retain the IDs. Cleaning completed outbox rows must preserve deduplication and echo recognition.
