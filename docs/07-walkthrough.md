# Ten-minute design walkthrough

Open [System design](03-system-design.md) before the call. Use one contact throughout. Priya starts with phone 111 and city Delhi in both systems. Sales changes her phone to 222. Finance still has the old form open and changes her city to Noida.

| Time | Show | Main point |
|---|---|---|
| 0:00–1:00 | [Assumptions](03-system-design.md#1-assumptions-and-open-questions) | Which guarantees depend on the client? |
| 1:00–2:00 | [Context and architecture](03-system-design.md#21-system-context-diagram) | Who calls whom and where does the network boundary sit? |
| 2:00–3:00 | [Inbound](03-system-design.md#5-inbound-synchronization) and [outbound](03-system-design.md#6-outbound-synchronization) | What does a successful save guarantee? |
| 3:00–4:30 | [Conflicts](03-system-design.md#7-conflict-resolution) | Which value wins, and whose work survives? |
| 4:30–5:30 | [Duplicates and ordering](03-system-design.md#8-duplicate-and-out-of-order-events) and [loops](03-system-design.md#9-synchronization-loop-prevention) | Which messages represent new edits? |
| 5:30–6:45 | [Lost replies](03-system-design.md#63-lost-replies-and-expired-leases) | What if Salesforce accepted a request just before we crashed? |
| 6:45–7:45 | [Recovery sequence](03-system-design.md#101-recover-both-directions) | What survives six hours offline? |
| 7:45–9:15 | [Recovery arithmetic](03-system-design.md#102-six-hours-at-assumed-peak-traffic) | How much capacity is actually available? |
| 9:15–10:00 | [Alerts and scope](03-system-design.md#11-monitoring-and-alerting) | How would we know the system was falling behind? |

## Speaker notes

### 0:00–1:00 · Open with the assumptions

“Both teams can edit customers and contacts. While both systems are healthy, each team should see the other team's changes within 30 seconds. The client also needs to know who changed a field and when, even after a later correction.”

Start with the question that affects feasibility. If two phone edits are missed, can Salesforce return both edits with their actors and times? A snapshot can recover the latest number alone. Confirm the starting record matches, whether webhooks identify changed fields and how Salesforce identifies our own writes. The five million records describe scale. The estimated traffic is 40 edits per second at peak and four in a quiet hour, split evenly.

### 1:00–2:00 · Point to the two arrows

“Sales uses Salesforce. Finance and Customer Success use the portal. Salesforce calls our webhook when Sales edits Priya's phone. Our backend calls Salesforce's REST API when Finance saves her city.”

Show the second diagram. One TypeScript service handles both directions. PostgreSQL keeps work durable. Redis lets multiple instances share a single outbound request budget. Point out that only HTTPS crosses between the systems.

### 2:00–3:00 · Trace one save

The portal sends only the edited city. In one transaction we save the city, the actor and time, a request receipt and pending work. A successful save confirms local persistence. If the process stops here, the next instance can still find the edit. Check the outbox at startup and every second while idle. Keep fetching while capacity remains.

For a new contact, resolve the customer first. If its webhook comes first, keep the validated event and resume when the customer arrives.

### 3:00–4:30 · Change one detail

Priya ends up with phone 222 and city Noida. The old phone on the finance form never overwrites Sales' work. Now let both people change the city. Compare the portal's server time and Salesforce's event time for that field under the record lock. Keep both history entries. Explain that a Salesforce priority on exact cross-system ties is provisional and depends on client agreement.

Show the late webhook example. A single message can lose the phone comparison and win the city comparison. We use the same indexed history to explain each decision. Before any queued send, recheck whether a competing Salesforce edit already won.

### 4:30–5:30 · Separate a repeat from an echo

“A duplicate repeats an event ID. An echo can have a brand-new event ID.”

Commit the receipt and its effects together. If the sender retries after a lost acknowledgement, return the saved result. Then use the [mixed webhook](05-api-contracts.md#salesforce-webhook). Salesforce returns the city we wrote and a new owner assigned by automation. Confirm the city using its operation reference and apply the independent owner change. Ask what evidence the client's integration provides for this distinction.

### 5:30–6:45 · Explain a crash after the call

Describe a create that succeeded before the reply disappeared. A 15-second lease permits another sender to investigate. Look up the unique portal ID and link the existing record. If an update outcome is still unknown, hold later sends for that record while others continue. A temporary rejection gets a scheduled retry. Five consecutive availability failures pause calls across senders.

Mention the decision to preserve order within a record and process different records concurrently. Coalescing could skip workflow transitions, so assume one call for every eligible edit.

### 6:45–7:45 · Recover in both directions

“The outbox tells us what the portal still owes Salesforce. The checkpoint tells us where to look for Salesforce changes we missed.”

Resume from the last committed cursor and replay into the normal inbound checks. A repeated page is safe. Recheck winning values before draining older portal work. Point out the difference between an expired cursor and a temporarily unavailable feed. An expired cursor needs an authoritative recovery source.

### 7:45–9:15 · Show the division

1. Six hours is 21,600 seconds. At 20 edits per second on each side, we plan for 432,000 pending writes and up to 432,000 missed source edits.
2. Two instances with ten slots each at 200 ms per call could sustain 100 calls/s on average. The shared operating limit is 80. Subtract 20 live writes, five replay reads and five retries or checks. That leaves 50 backlog writes/s.
3. Divide 432,000 by 50 and then 60. The outbound estimate is **144 minutes**. Retrieving 432,000 missed edits in pages of 200 at five pages/s takes **7.2 minutes**.
4. If sends wait for all pages, 8,640 more portal edits arrive. The staged estimate is **7.2 + 440,640 / 50 / 60 = 154.08 minutes**. Call out the assumed page size, sustained throughput and possible extra verification reads.

### 9:15–10:00 · Close on the operating limits

Point to the three escalation thresholds. Page for a healthy-period delay over 30 seconds, a backlog over 1,200 and growing for five minutes, or a blocked item older than five minutes. During declared recovery, check progress against the drain estimate.

“The two client answers I would seek first are whether every missed edit can be recovered and whether returning writes can be traced field by field. Those answers decide how much of the history guarantee we can demonstrate.”

## References for questions after the walkthrough

- [Client questions and consequences](02-assumptions-and-questions.md)
- [Data model, indexes and transaction boundaries](04-data-model.md)
- [API examples and error handling](05-api-contracts.md)
- [Decisions and rejected alternatives](06-design-decisions.md)
- [Acceptance checks and scope exclusions](01-requirements.md#acceptance-criteria)
