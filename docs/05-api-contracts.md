# API contracts

## Field edits and conflict checks

For an update, send only the fields the user edited. An omitted field stays untouched. An explicit `null` clears a nullable field under Q02. If the provider sends a full record, require a reliable list of changed fields or before-and-after values before treating fields as edits.

The portal takes the actor from the authenticated session and assigns `savedAt` on the server. A Salesforce webhook supplies `eventId`, `changedBy`, `occurredAt` and `changedFields`. A late webhook can win for one field and lose for another. Acknowledge after committing the outcome for all fields.

On HTTP 412, use the verified remote changes to re-evaluate each field under [section 7](03-system-design.md#7-conflict-resolution). Preserve independent edits. If only a snapshot is available and the winning edit cannot be established, hold the affected work for verification before retrying.

## Idempotency and uncertain outcomes

| Interface | Retry contract |
|---|---|
| React to portal | Generate one `Idempotency-Key` per user save and reuse it on retries. Scope it to the authenticated actor. Return the original result for an identical request. Return HTTP 409 if the same key changes the operation, target or payload. |
| Salesforce to portal | Use the verified Salesforce source and `eventId` for delivery identity. Return HTTP 200 after commit, including for an identical redelivery. Flag conflicting reuse and return HTTP 409. A returning portal write may have a new event ID, so verify the original outgoing reference separately under Q07. |
| Portal to Salesforce, create | Use the standard create operation with an existing unique External ID field containing the stable portal record ID. On a lost reply or duplicate-key response, look up that ID. Link a verified match. Retry an absent create only with the same enforced unique ID. If verification is unavailable, hold the entry for review. |
| Portal to Salesforce, update | PATCH the mapped Salesforce record with eligible changed fields. Use `If-Unmodified-Since` against the Salesforce version used for the decision when supported. On HTTP 412, fetch the changed record and reassess conflicts before sending. A timeout requires verification of the original operation before replay. |

The portal's request key applies to our own API. A Salesforce External ID identifies a record, while the outgoing reference from Q07 identifies an individual edit. Automatic verification depends on the client's existing fields, permissions and event metadata. An unresolved operation stays visible for review and holds later sends to the same record.

Salesforce references include [External ID uniqueness and upsert behavior](https://developer.salesforce.com/docs/platform/api-rest/guide/resources-sobject-upsert-patch.html), [lookup by External ID](https://developer.salesforce.com/docs/platform/api-rest/guide/using-resources-retrieve-with-externalid.html) and [conditional updates](https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-conditional-requests.html).
