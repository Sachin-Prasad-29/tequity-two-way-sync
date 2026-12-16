# API contracts

All examples use JSON over HTTPS. The portal routes are proposed contracts. The record API uses the client's Salesforce instance and supported API version. Confirm the organization-specific mapping, authentication and replay assumptions in [Q02–Q10](02-assumptions-and-questions.md).

## Portal saves

Require an authenticated portal session, permission to edit the target and one `Idempotency-Key` per intentional save. Derive the actor from the session. The server assigns `savedAt` under the record lock. Reject a client-supplied actor override.

| Method and route | Request body | Successful response |
|---|---|---|
| POST /api/customers | Name, status and owner | 201 with local ID and sync state |
| PATCH /api/customers/{id} | Nonempty subset of customer fields in `changedFields` | 200 with local result |
| POST /api/contacts | Full name, owner and customer ID, plus optional phone, email and city | 201 with local ID and sync state |
| PATCH /api/contacts/{id} | Nonempty subset of contact fields in `changedFields` | 200 with local result |

Example customer create and contact create bodies follow in dependency order. The contact uses the local ID returned for its customer.

```json
{"name":"Acme","status":"Active","owner":"005000000000001"}
```

```json
{
  "fullName":"Priya Shah",
  "owner":"005000000000001",
  "customerId":"211e42e0-125d-4ad9-bf03-5b3d49a1ef70",
  "phone":"111",
  "city":"Delhi"
}
```

Finance changes the city with `PATCH /api/contacts/8e03b056-2f24-4b38-a9b8-02c92a965298` and `Idempotency-Key: save-204`.

```json
{"changedFields":{"city":"Noida"}}
```

Return the following result after the local transaction commits. A replay of the same save returns the original result. Refresh the record to see its current state.

```json
{
  "id":"8e03b056-2f24-4b38-a9b8-02c92a965298",
  "savedAt":"2026-11-02T11:30:05.000Z",
  "syncStatus":"PENDING",
  "changedFields":{"city":"Noida"}
}
```

**Validation.** Allow only fields listed in [requirements](01-requirements.md#records-and-scale). Confirm required fields and status values with the client. Validate ID references, field types, lengths and email syntax. Preserve phone numbers as strings. Omitted fields stay unchanged. Explicit null clears a nullable field. Reject the whole request on malformed input. A valid field that loses a conflict remains in history.

## Salesforce webhook

`POST /webhooks/salesforce` accepts one event. Verify the configured sender and signature on the raw request before accepting the actor or organization. Under Q09, use a signed delivery timestamp for replay protection, independent of the original edit time. A legitimate retry can have a fresh signature and the same event ID. Confirm the actual signing method with the client.

The first example follows the brief. Use the authenticated organization plus `eventId` to identify redeliveries. Require a valid object type, provider record ID, UTC event time, actor and changed fields. Use the provider's operation indicator for a creation if available. An unknown ID with a partial payload needs verification before insertion.

```json
{
  "eventId":"evt_1001",
  "recordId":"0031A00000Abc",
  "objectType":"Contact",
  "occurredAt":"2026-11-02T11:30:04.000Z",
  "changedBy":"sales.user@client.example",
  "changedFields":{"phone":"222"}
}
```

The second example shows the extra evidence needed under Q07. The illustrative `fieldOrigins` extension identifies the portal's actual city write and an independent automation edit. An equivalent provider audit lookup is acceptable. Confirm availability before relying on this extension.

```json
{
  "eventId":"evt_1002",
  "recordId":"0031A00000Abc",
  "objectType":"Contact",
  "occurredAt":"2026-11-02T11:30:06.000Z",
  "changedBy":"integration@client.example",
  "changedFields":{"city":"Noida","owner":"005000000000002"},
  "fieldOrigins":{
    "city":{"operationId":"05461cdb-a623-49fc-9171-e591345c3955"},
    "owner":{"changedBy":"assignment-rule@client.example"}
  }
}
```

Match the operation, target and sent value. Confirm the city once and apply the owner change using its own actor. If a full record arrives, require a reliable change list or before-and-after values. Defer ambiguous cases for verification.

| HTTP result | Meaning |
|---|---|
| 200 | Committed event or identical completed redelivery. Example `{"eventId":"evt_1001","status":"APPLIED"}`. |
| 202 | Validated and durably deferred, for example `{"eventId":"evt_1003","status":"DEFERRED","reason":"MISSING_CUSTOMER"}`. An identical retry returns 202 until resolved. |
| 400 / 422 | Malformed JSON or invalid fields. Return a field-specific error. |
| 401 / 403 | Missing or invalid authentication, or caller lacks permission. |
| 409 | Reused request or event ID with conflicting contents. Investigate the conflict. |
| 503 | Local transaction could not commit. Allow redelivery with the same identity. |

## Salesforce record API

The backend uses OAuth bearer credentials and an instance URL with base path `/services/data/vXX.X/sobjects`. Confirm the object names and supported fields using the client's metadata. These examples assume Customer maps to Account, status to `Status__c`, and portal ID to a unique `Portal_Id__c`. The client must confirm a lossless mapping from full name to writable contact name fields. The split below is agreed example data for Priya Shah. Ambiguous names need the client's mapping rule.

| Operation | Request relative to base | Result |
|---|---|---|
| Create | POST /Account or /Contact with required fields and unique portal ID | 201 with remote ID |
| Update | PATCH /Account/{id} or /Contact/{id} with eligible fields | 204, empty body |
| Verify create | GET /Contact/Portal_Id__c/{portalId} or equivalent Account lookup | 200 with matched record, or 404 if absent |
| Check current version | GET /Contact/{id} or /Account/{id} | Retrieve current values and version for conditional writes |

Example Salesforce contact create after linking its customer, followed by the response.

```json
{
  "Portal_Id__c":"8e03b056-2f24-4b38-a9b8-02c92a965298",
  "FirstName":"Priya",
  "LastName":"Shah",
  "AccountId":"001000000000001",
  "OwnerId":"005000000000001",
  "Phone":"111",
  "MailingCity":"Delhi"
}
```

```json
{"id":"003000000000001","success":true,"errors":[]}
```

For a city update, use `PATCH /Contact/003000000000001` with the verified remote version in `If-Unmodified-Since`, for example `Mon, 02 Nov 2026 11:30:04 GMT`. The following body leaves the phone untouched.

```json
{"MailingCity":"Noida"}
```

Use a cached version only when it represents the Salesforce state used for the conflict decision. Fetch missing versions through the same limiter. A timestamp condition is a weak check. If a version is ambiguous, verify individual edits before overwriting a disputed field. On 412, read changes and repeat the [field comparison](03-system-design.md#7-conflict-resolution). Retain every original operation reference for Q07.

## Recovery and error handling

**Assumed history interface (Q03).** Ask the provider for changes after the last committed cursor, through a fixed end cursor, with a target page size of 200. The following JSON describes the required data. The actual route and cursor format depend on the client integration.

```json
{"after":"cursor-74","through":"cursor-90","limit":200}
```

```json
{
  "events":[{
    "eventId":"evt_1001",
    "recordId":"0031A00000Abc",
    "objectType":"Contact",
    "changedBy":"sales.user@client.example",
    "occurredAt":"2026-11-02T11:30:04.000Z",
    "changedFields":{"phone":"222"}
  }],
  "nextCursor":"cursor-90",
  "hasMore":false
}
```

| Salesforce outcome | Backend action |
|---|---|
| 400 or invalid field | Record the reason, block the record and request correction. |
| 401 | Renew credentials once, then retry through the limiter. Escalate persistent failures. |
| 403 | Inspect the provider error code. Honor quota errors as throttling. Escalate denied permissions. |
| 404 | Check the record mapping. A missing update target requires reconciliation before creating anything. |
| 412 | Re-evaluate the remote change before issuing a new conditional request. |
| 429 or quota rejection | Share the cooldown across senders. Honor the provider's retry delay. |
| Timeout, lost reply or 5xx | Verify ambiguous writes. Schedule backoff when the failure is known to have prevented the write. |

If a create reply is lost, look up the unique portal ID before retrying. An uncertain update needs evidence for the specific operation. Hold unresolved work for review. The [retry policy](03-system-design.md#65-retries-and-prolonged-outages) applies to all attempts.

For portal errors, return a stable code and request reference. Avoid logging the full record.

```json
{"code":"INVALID_FIELD","field":"customerId","requestId":"save-205","retryable":false}
```

Salesforce references include [record updates](https://developer.salesforce.com/docs/platform/api-rest/guide/resources-sobject-retrieve-patch.html), [External ID uniqueness and upsert behavior](https://developer.salesforce.com/docs/platform/api-rest/guide/resources-sobject-upsert-patch.html), [lookup by External ID](https://developer.salesforce.com/docs/platform/api-rest/guide/using-resources-retrieve-with-externalid.html) and [conditional updates](https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-conditional-requests.html).
