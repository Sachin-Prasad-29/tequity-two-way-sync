# Two-way sync requirements

## Business problem

Sales staff work in Salesforce. Finance and customer-success staff work in the Tequity portal. Both teams can edit the same customers and contacts. Each team needs to see the other team's changes and be able to explain how a field reached its current value, including who changed it and when.

## Records and scale

| Record | Business fields in scope |
|---|---|
| Customer | Name, status, owner |
| Contact | Full name, phone, email, city, owner and the customer the contact belongs to |

Production contains **5 million customers and contacts combined**. This count describes the records the system supports. Peak and quiet-hour edits per second are separate workload inputs that the brief leaves open. The field list above follows the explicit record definitions and portal example, which place city on the contact.

## Functional requirements

| ID | Required behavior |
|---|---|
| FR-01 | A customer or contact created on either side appears on the other side. A subsequent update changes the corresponding record and preserves its relationship to the correct customer where applicable. |
| FR-02 | Concurrent edits to different fields of one record both survive, whether made in the same system or in opposite systems. |
| FR-03 | When edits compete for the same field, both systems converge on one current value. The choice must be explainable using a stated rule. |
| FR-04 | Preserve the values, actors and times of individual field edits, including superseded edits and edits that lose a conflict. |
| FR-05 | Repeated delivery of the same Salesforce webhook has the effect of one edit, including in history. |
| FR-06 | Apply webhooks correctly when they arrive out of order. A late delivery can contribute to history or change a different field without reverting a newer value. |
| FR-07 | When a portal update returns as a Salesforce webhook, recognize its effect without starting another round of updates or counting another user edit. |
| FR-08 | Keep pending outbound work while Salesforce is unreachable or asks us to slow down. Resume delivery when Salesforce permits it. Account for Salesforce edits whose webhooks never reach the portal. |

## Non-functional requirements

| ID | Requirement | Measure of success |
|---|---|---|
| NFR-01 | Normal sync latency | While both systems are up, a create or update on either side is visible on the other within **30 seconds**. This is the worst case. Everyday sync should land sooner. |
| NFR-02 | Durability | Pending calls to Salesforce survive a restart of our own process, including a restart during an outage. |
| NFR-03 | Recovery capacity | Handle a **six-hour** Salesforce API outage. After service returns, drain pending work as fast as the allowed rate permits. Calculate catch-up time in minutes for the assumed workload. Catch-up has a separate target from normal sync. |

## Constraints

- Salesforce owns its application and database. The portal owns its copy in PostgreSQL. HTTPS over the public internet is the only path between the systems.
- Salesforce calls our webhook endpoint. Our side checks the incoming message and applies the change to portal data. For portal changes, our side calls the Salesforce record API to create or update a record.
- The outbound Salesforce record API limit is **100 requests per second**, counting retries. Incoming webhooks fall outside that limit. Honor any request from Salesforce to slow down.
- The brief guarantees sample webhook fields including event ID, record ID, object type, event time, actor and changed fields. Payload shape beyond that example, ordering guarantees and additional Salesforce APIs require explicit assumptions.

## Acceptance criteria

| Scenario | Observable result or review check |
|---|---|
| Normal create and update | Exercise customer and contact creation from each side. Under the stated healthy workload, the corresponding record appears on the other side within 30 seconds. Edit a field there and verify the update reaches the original record within 30 seconds. |
| Concurrent edits | Change a contact's city and phone concurrently. Both values survive. Repeat with two edits to the phone. Both copies show the value selected by the stated rule and history identifies both values, actors and times. Cover same-side and cross-system saves. |
| Duplicate delivery | Deliver the same phone-change webhook twice. The phone reflects the edit and history contains one occurrence of that edit. |
| Out-of-order delivery | Deliver the second of two successive Salesforce phone edits first. After both arrive, the second value is current and both edits are in history. If the delayed edit changed only the city, its city change also survives. |
| Returning webhook | Save a city in the portal, apply it in Salesforce and deliver the resulting webhook. Both copies show the city. The exchange stops with one user edit in history. |
| Mixed webhook | Return that city together with a genuine owner change. Count the city edit once and retain the new owner and the actor responsible for it. |
| Contact before customer | Deliver the contact first, then its customer. The contact eventually appears once, linked to the correct customer. |
| Lost create response | Interrupt the connection after the remote create succeeds. Recover the original record ID without creating a second customer or contact. |
| Throttling and restart | During a six-hour outage, accept portal edits and restart the sync process. Pending work survives. After recovery, verify delivery while counting every outbound attempt, including retries, against the cap and honoring any lower limit Salesforce requests. |
| Recovery estimate | State peak and quiet edit rates, the traffic assumed during the outage and the share requiring outbound calls. Show the backlog in requests, divide by the requests per second available for catch-up after ongoing work and retries, then convert seconds to minutes. |
| Missing Salesforce history | Consider a phone changed twice in Salesforce during the outage with neither webhook delivered. Show how both values, actors and edit times can be recovered under the stated Salesforce capability. If only the final value is retrievable, record the unmet history requirement explicitly. |

## Out of scope

- Propagating deletes.
- Building a visual UI or Salesforce login screens.
- Deploying to a second region.
- Load testing against real Salesforce.
- Delivering a production-ready service. Code is optional. Any demo uses a fake Salesforce service.

Measure the healthy deadline from the original successful save to the first read that reflects it on the other side. When edits compete, check the winning field value and the history of both edits. Report any missed deadline, including one caused by a delayed webhook.

The [client questions](02-assumptions-and-questions.md) cover initial alignment, missed edits and the capabilities needed to meet these checks. The [system design](03-system-design.md) describes the proposed behavior.

Source: [Round 1 problem statement](../reference/Round1-Problem%20Statement.html).
