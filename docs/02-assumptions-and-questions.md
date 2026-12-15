# Assumptions and questions for the client

## Five questions from the assessment

The answers below are provisional. Traffic figures are planning estimates, and Salesforce recovery capabilities need client confirmation.

| Client question | Working assumption | Reason | Impact if incorrect |
|---|---|---|---|
| Q01. How many edits per second happen at peak, and how many in a quiet hour? | Use 40 total edits/s at peak and 4 total edits/s during a quiet hour, split equally between systems. For a conservative first estimate, use peak traffic throughout the six-hour outage and recovery. | This supplies explicit example inputs for the required arithmetic, including 20 new portal edits/s during catch-up. | Replace these figures with measured rates and repeat the calculation. If live calls consume all allowed capacity, the backlog cannot shrink while that load continues. |
| Q02. Does a webhook carry changed fields only, or the whole record? | It lists only edited fields. A missing field means untouched. An explicit null means cleared where clearing is allowed. | The example sends only the phone number. Knowing what was edited protects an independent change to the city. | For full records we need a reliable way to identify the edited fields, such as a change list or before-and-after values. We also need the client's actual convention for clearing a field. |
| Q03. Can we ask Salesforce for records that changed during the 6 hours, or are those changes gone unless we already have them? | For complete recovery we assume the client can grant access to individual changes for the outage and the time needed to catch up. This capability is unconfirmed. | If a phone changed twice and both webhooks were lost, reading the final phone number tells us nothing about the first edit's value or editor. | If only current records are available, we can restore current values but cannot reconstruct every missed edit. If Salesforce provides neither changed records nor edit history, missed changes may be unrecoverable. Report the resulting gap to the client. |
| Q04. When two portal users edit the same field, what does the other user see, and what do we send Salesforce? | For discussion, the later accepted edit wins. Both users see the chosen value on refresh, Salesforce receives the chosen value if needed, and both edits remain in history. Ask the client how to break a tie and whether any field has a preferred owner. | This gives the client a concrete outcome to review for both same-side and opposite-side edits. | If stale saves should be rejected, a team has priority, or users must resolve conflicts themselves, the save behavior and the rule for sending updates change. |
| Q05. What do we trust for order on a portal edit, given that the sample has no time field? | On a portal save we use the signed-in user and the server-generated timestamp `savedAt` recorded on successful save. On Salesforce we use the event's changedBy and occurredAt. We assume the two clocks are close enough for the client's conflict policy. | The portal example gives no time. A user's device clock and the time a webhook arrives can both misrepresent edit order. | If actors or clocks are unreliable, we need a trusted identity or ordering signal. Even with good clocks, equal timestamps need a tie rule. |

## Two additional client questions

| Client question | Working assumption | Reason | Impact if incorrect |
|---|---|---|---|
| Q06. Are the five million existing records already matched across the two systems? | Existing records have a known match. For a new record, we can retain the link between its portal and Salesforce IDs. | The brief describes ongoing edits and gives a record ID in both samples. It does not describe an initial import. | We need an initial comparison and a client rule for ambiguous matches, including people created independently on both sides. |
| Q07. Can we identify a repeated webhook and recognize a webhook caused by our own update? | A redelivery keeps the same event ID. For an update we sent, we assume Salesforce provides a way to link its webhook back to that update. | A repeated delivery and a returning portal write are different cases. A real user can also enter the same value twice. | If either signal is unavailable, we need another verifiable way to distinguish the cases before promising accurate history and loop prevention. |

**Agreed field meaning.** Billing city in the story and city in the field list both refer to the contact city. The sample portal edit uses this same field.

Related documents: [Requirements](01-requirements.md) and [assessment brief](../reference/Round1-Problem%20Statement.html).
