# PostgreSQL data model

One client uses one Salesforce organization (Q09). PostgreSQL retains the current business values, evidence of each edit and any unfinished work. The business tables supply portal reads. Only conflict checks need the history index.

## Entity relationships

```mermaid
erDiagram
    customers ||--o{ contacts : owns
    customers o|--o{ edit_history : describes
    contacts o|--o{ edit_history : describes
    customers o|--o{ sync_outbox : targets
    contacts o|--o{ sync_outbox : targets
    portal_save_receipts o|--o{ edit_history : originates
    webhook_receipts o|--o{ edit_history : originates
    sync_checkpoints {
        text stream PK
        text committed_cursor
        text end_cursor
    }
```

Each history or outbox row targets exactly one customer or contact. A receipt can have zero history rows, for example a pure echo. The checkpoint tracks a whole feed independently of individual records.

## Table definitions

IDs below are local UUIDs unless explicitly marked as text. Times use `timestamptz`. Fields marked `?` may be null. All others are required, except when generated. Use a database clock in UTC for local timestamps.

| Table | Columns and constraints |
|---|---|
| `customers` | `id` PK, `name text`, `status text`, `owner_id text`, plus the shared business columns below. |
| `contacts` | `id` PK, `customer_id` FK to customers, `full_name text`, `phone text?`, `email text?`, `city text?`, `owner_id text`, plus shared business columns. Index `customer_id` for membership and pending child lookups. |
| `portal_save_receipts` | PK on `(actor_id text, request_key text)`, `edit_id text UNIQUE`, `fingerprint text`, `http_status smallint`, `response jsonb`, `saved_at`. Persist the canonical request hash and original result in the successful transaction. |
| `webhook_receipts` | PK on `(org_id text, event_id text)`, `fingerprint text`, `received_at`, `state text`, `envelope jsonb?`, `missing_sf_id text?`, `next_check_at?`, `error_code text?`. States are APPLIED, ECHO, DEFERRED or BLOCKED. Retain the envelope while unresolved. Index deferred rows by missing ID and due time. |
| `edit_history` | Target columns below, `field_name text`, `field_value jsonb` (JSON null for a clear), `actor_id text`, `source text`, `edit_id text`, `edited_at`, `source_rank smallint`, `source_seq bigint`, `recorded_at`. The unique index below is the logical key. Source and edit ID trace to the originating receipt. |
| `sync_outbox` | `operation_id` PK, target columns, `sequence_no bigint`, `action text` (CREATE, UPDATE or CORRECT), `field_edits jsonb` containing values and their source edit references, `sent_fields jsonb?`, `status text`, `created_at`, `next_retry_at`, `attempt_count integer`, `lease_token uuid?`, `lease_until?`, `attempt_started_at?`, `last_error text?`, `completed_at?`. Unique on object type, record ID and sequence. |
| `sync_checkpoints` | `stream text` PK, `committed_cursor text`, `end_cursor text?`, `lease_token uuid?`, `lease_until?`, `updated_at`. Start at the agreed baseline cursor. Store the provider's opaque position exactly as received. |

**Shared business columns.** Each business table has a nullable, unique `salesforce_id text`, `remote_version text?` for conditional writes and `last_sequence bigint DEFAULT 0`. The local ID stays stable across retries and supplies the external key for portal creates. Store the customer reference in the contact row as a local ID and translate it at the boundary. Resolve missing links before inserting the contact.

**Target integrity.** In history and outbox, use nullable `customer_id` and `contact_id` foreign keys with a check that exactly one is present. Generate `object_type` from the populated key and `record_id` from their coalesced value. Both IDs always refer to the target itself. For a contact's parent change, store the new parent ID in the edited value.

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
## Outbox indexes and states

```sql
CREATE INDEX outbox_ready ON sync_outbox (next_retry_at, created_at)
    WHERE status IN ('PENDING', 'RETRY_WAIT');
CREATE INDEX outbox_predecessors ON sync_outbox (object_type, record_id, sequence_no)
    WHERE status NOT IN ('COMPLETED', 'SUPERSEDED');
CREATE INDEX outbox_expiry ON sync_outbox (lease_until)
    WHERE status IN ('PROCESSING', 'RECOVERY');
CREATE INDEX outbox_recovery ON sync_outbox (next_retry_at)
    WHERE status = 'RECOVERY';
```

New work starts PENDING with a zero attempt count and a due time of now. Enforce the seven states below with a check constraint. Before claiming a ready row, exclude any earlier unresolved sequence for the same target, including locked rows. Claim under `FOR UPDATE SKIP LOCKED` in a short transaction.

| State | What releases the next edit? |
|---|---|
| PENDING, PROCESSING, RETRY_WAIT | Keep later sends waiting through the attempt and any scheduled retry. |
| RECOVERY | Verify the original outcome before sending again. Reclaim expired verification leases. |
| BLOCKED | Require a recorded resolution, such as corrected mapping or confirmed rejection. |
| COMPLETED, SUPERSEDED | Release the next sequence. Record the terminal time and why any fields were omitted. |

## Transaction boundaries

1. **Portal save.** Claim the request key, lock the business record and increment its counter. Write history, current values, the response receipt and eligible outbox work together. Use the same sequence for that save's history and outgoing edit. A competing identical key returns the committed response.
2. **Webhook or replay.** Reserve the event ID, resolve the mapping, lock the target and commit history, resulting values and receipt. If a dependency is missing, commit only a validated DEFERRED receipt. Resume it under a receipt lock and mark it APPLIED with its effects. For a concurrent create, let the unique Salesforce ID arbitrate and retry the lookup on collision.
3. **Delivery.** Set a fresh token and 15-second lease using database time. Under the valid token persist the exact outgoing fields, attempt start and incremented count before dispatch. Keep HTTP outside the transaction. Complete under that same unexpired token and commit any new remote mapping together. A stale owner must stop when its update affects zero rows. Preserve uncertain attempt details through recovery.
4. **Replay.** Only the current checkpoint lease holder can advance the cursor. Commit receipts before advancing. A crash between those steps repeats a page safely. Release deferred work through its own indexed scan, independently of the cursor.

## Retention and growth

Keep field history for the agreed audit period. Index maintenance grows with edits, even when the five million business records stay constant. Measure index sizes and lookup time before adding partitions. Keep a compact terminal outbox record with operation ID, target, sent fields and edit references throughout the longest echo, retry or replay window. Remove bulky diagnostics first. Retain receipt identities and operation evidence while the client's maximum replay window is unknown. Never purge unresolved work.
