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

## Field history and winner lookup

`edit_history` is the single source of field ordering information. Store one row per genuine field edit. Keep the submitted value (including an explicit clear), actor, source, original edit time and stable edit ID. A multi-field save shares one edit ID. For portal edits, generate a unique server-side edit ID after deduplicating the client's save request. For Salesforce, use the original event ID across delivery and replay.

Use `edited_at` for the source timestamp, `source_rank` of 1 for Salesforce and 0 for the portal, and `source_seq` for the portal save sequence or 0 for Salesforce. All ordering columns are required. The rank implements the provisional tie preference in Q04. The final ID comparison uses a fixed byte order.

```sql
CREATE UNIQUE INDEX edit_history_once_per_field
    ON edit_history (object_type, record_id, field_name, source, edit_id);

CREATE INDEX edit_history_winner
    ON edit_history (object_type, record_id, field_name,
                     edited_at DESC, source_rank DESC, source_seq DESC,
                     edit_id COLLATE "C" DESC);

SELECT field_value, edited_at, source, edit_id
FROM edit_history
WHERE object_type = $1 AND record_id = $2 AND field_name = $3
ORDER BY edited_at DESC, source_rank DESC, source_seq DESC, edit_id COLLATE "C" DESC
LIMIT 1;
```

Run this lookup after inserting the edit under the record lock. For the outbound check, add `AND source = 'SALESFORCE'` before ordering. For existing records, exclude events already reflected in the agreed starting snapshot (Q06) from current-value decisions. Keep the snapshot value until the first subsequent field edit. Preserve the winning row for every field during any future history archival.
