# Tequity two-way sync — chat history

---

## Turn 01

### User

[Round1-Problem Statement.html](../reference/Round1-Problem%20Statement.html)

Okay so we are starting this new chat session. In this session we are going to build a system . So I have given you a html file for the problem in which actually I got the task where I have a Assessment task to build a system. It's a sync system. You can go through the problem carefully from this PDF file.
After that you have to act as my peer and a senior software architect which is expert in building system, scalable system. So go through the problem, collect all the needful information which is needed. Identify all the functional requirements, non-functional requirement, all the tasks which we need to do. What the problems are not properly written and what we can assume. So go through this and we can have a start our discussion from this.

Do not propose the architecture or solution yet. First let make sure you and me understand the problem completely&#x20;
may be I not properly understood the problem or may be you are in wrong path so first lets discuss the problem first


### Assistant · progress

I’ll read the problem statement and separate the explicit requirements from ambiguities and assumptions. We’ll focus on understanding the task first, without proposing an architecture or solution.


### Assistant

I’ve read the [problem statement](<C:/Users/skpko/OneDrive/Documents/Round1-Problem Statement.html>) carefully. The supplied file is HTML, and it contains the full assessment.

**My understanding: we need two independently editable copies of customer and contact data to stay consistent, while preserving the history of every change—even when messages are duplicated, delayed, reordered, or lost during an outage.**

We’ll keep this discussion at the requirements level. The document’s submission instructions are assessment requirements, not instructions to start implementing or submitting anything now.

**What the business needs**

Sales teams use Salesforce. Finance and customer-success teams use Tequity’s existing portal. Each system has its own database; the portal uses PostgreSQL.

Both teams can create and update records. Neither system is described as the universal authority.

For example:

- A salesperson changes a contact’s phone in Salesforce.
- A finance user changes that same contact’s city in the portal.
- Both changes must survive and appear on both sides.
- If both users change the phone, there must be one justified current value, while both edits remain in history with their actors and times.

That last distinction matters: **preserving a change does not mean keeping it as the current value. Keeping its history is also part of correctness.**

**Explicit functional requirements**

| Area | Required behavior |
|---|---|
| Records | Synchronize customers and contacts. |
| Customer fields | Name, status, owner. |
| Contact fields | Full name, phone, email, city, owner, and associated customer. |
| Creation | Records can originate on either side and must appear on the other. |
| Updates | Changes can originate on either side and must propagate. |
| Different-field edits | Concurrent edits to different fields of the same record must both survive. |
| Same-field edits | Select one current value using an explainable rule; preserve the competing edits in history. |
| History | Preserve earlier values, who changed them, and when. |
| Duplicate webhooks | Repeated delivery must not produce an incorrect repeated effect. |
| Out-of-order webhooks | Arrival order must not silently determine which value is current. |
| Sync loops | Our update returning as a Salesforce webhook must not create endless exchanges. |
| Outage recovery | Preserve pending outbound work and address Salesforce changes whose webhooks never arrived. |
| Restart recovery | Pending Salesforce calls must survive our process restarting. |
| Throttling | When Salesforce asks us to slow down, retain the work and slow down. |

The fixed communication boundaries are also explicit: Salesforce sends HTTPS webhooks to us; we call Salesforce’s record API for creates and updates. We do not share or directly access Salesforce’s database.

**Non-functional requirements and constraints**

| Area | What the brief actually specifies |
|---|---|
| Data volume | **5 million records total**, combining customers and contacts. This is not an edit-rate estimate. |
| Normal sync latency | **30 seconds maximum** while both systems are up; ordinary sync should be faster. This is stated as a worst case, not an average or percentile. |
| Outbound API limit | **100 requests/second maximum**, including retries. Incoming webhooks do not consume this allowance. |
| Outage duration | Handle Salesforce API unavailability for **6 hours**. |
| Catch-up | Separate from the normal 30-second target. Calculate recovery time in minutes using an explicitly assumed edit rate. |
| Durability | Pending work must survive process restarts. |
| Explainability | Be able to justify current values and trace previous edits. |
| Operational visibility | The eventual design must name three monitored numbers and escalation thresholds. |

Peak and quiet-hour traffic are deliberately unspecified. There is also no explicit availability percentage, history retention duration, or fixed catch-up deadline.

**The important ambiguities**

Some gaps are deliberate design questions. Others are wording inconsistencies or missing capabilities that affect whether the requirements are achievable.

| Open point | Why it matters |
|---|---|
| **Can missed Salesforce changes be retrieved later?** | The brief explicitly says webhooks may never arrive. It does not guarantee any API for recovering those changes. |
| **Can we recover every historical edit, or only the latest record?** | These are different capabilities. A record that changed A → B → C during the outage might only expose C afterward. Retrieving C cannot reconstruct B, its actor, or its time. |
| **What makes one edit more authoritative than another?** | `occurredAt` is supplied, but there is no guarantee of synchronized clocks, unique timestamps, or comparable ordering across systems. No business priority is specified either. |
| **Where do a portal edit’s time and actor come from?** | The sample has `editedBy` but no time. A supplied email alone does not establish a trustworthy identity. |
| **Changed fields or a full record?** | A full record may contain unchanged, stale values. Those must not accidentally count as new edits. The brief asks us to state an assumption and explain the alternative. |
| **What happens during concurrent saves on the same side?** | The brief requires preservation, but does not specify stale-form behavior or what a portal user sees when their change loses a conflict. Salesforce-side behavior also matters. |
| **How do identities match across systems?** | The sample uses a Salesforce-looking ID. A newly created portal record may not yet have one. Independently creating the same real-world person on both sides is another unspecified case. |
| **What happens when a contact arrives before its customer?** | Contacts have a customer relationship, but ordering guarantees and missing-parent behavior are not given. |
| **What exactly does “both systems are up” mean?** | Salesforce could be reachable but throttling, rejecting requests, or delaying webhooks. The start and end of the 30-second measurement are unspecified. |
| **What does an ambiguous API result mean?** | A timeout might occur after Salesforce accepted a create. The brief does not specify how we can determine whether it succeeded. |
| **How does the initial 5-million-record state become synchronized?** | Initial import and pre-existing record matching are not explicitly included or excluded. |
| **What does “apply it before anything is stored” mean?** | This sentence is ambiguous: does “stored” mean business data, or literally any durable receipt of a webhook? We should flag it rather than silently choose an interpretation. |

There are also two scope inconsistencies worth recording:

- The narrative mentions correcting a **billing city**, but the explicit field list includes city only on **contacts**, not customers.
- Production explicitly uses PostgreSQL, while optional code must run with **Node.js alone**. The demo’s permitted persistence requirements need an explicit interpretation.

Other questions we should retain include field validation, clearing a field versus omitting it, owner identity mapping, webhook authenticity, permanent API rejections, and how long history must be retained.

**What we can provisionally assume—and what we should not assume**

Reasonable starting interpretations, pending our discussion:

- The explicit field list defines scope; “billing city” is imprecise narrative wording.
- The 5 million records describe current business records; history is additional data.
- A temporary difference between copies is acceptable within the stated sync window.
- The 30-second requirement concerns accepted, valid edits; rejected input needs separately defined behavior.
- No fixed recovery deadline exists beyond draining as quickly as the permitted capacity allows.

We should **not yet assume** that timestamps establish a reliable global order, that Salesforce retains all missed events, that record IDs match automatically, or that one API request always equals one edit.

Most importantly, **complete history recovery is impossible if the missing changes no longer exist anywhere accessible**. That is a requirement dependency we must expose, not something an implementation can fix by itself.

**What work the assessment actually requires**

The assignment is primarily a design exercise, estimated at about four hours. **Code is optional and its absence is explicitly not penalized.**

The required work is:

1. Establish the requirements, questions, and assumptions—including what changes if an assumption is wrong.
2. Break the problem into subproblems and justify their eventual implementation order.
3. Produce a buildable design document covering data, interfaces, both sync directions, conflicts, duplicates, ordering, loops, and outage recovery.
4. Calculate capacity and six-hour backlog recovery using stated traffic assumptions. Ongoing edits and retries during recovery must be accounted for if assumed.
5. Define three operational measurements and escalation thresholds.
6. Preserve the complete, unedited AI conversations and repository commit history.
7. Prepare a ten-minute walkthrough.

If we later choose to implement, the brief requires TypeScript on Node.js 20+, a fake Salesforce, a simple fresh-checkout demo, enforced rate limiting, and demonstrations of the specified failure cases.

Deletes, Salesforce login screens, a visual UI, a second region, real Salesforce load testing, and a production-ready service are explicitly excluded. The stated submission deadline is within 24 hours of receiving the assignment or before the interview, whichever is earlier; we do not yet know your actual deadline.

**The first thing I’d like us to align on:** when you read “no changes should be lost,” did you understand that as keeping the latest correct data, or as preserving **every earlier edit with its actor and time too**? The statement requires the latter, and that is the biggest factor in how we should understand this problem.

---

## Turn 02

### User

Okay so before going to start anything lets decide folder and file structure which we going to store&#x20;
we are going to use this project which is already selected 


### Assistant · progress

I’ll check the selected project’s existing files, then suggest a structure for the requirements, discussion notes, and eventual assessment deliverables.


### Assistant

We’ll use the selected project: [tequity-two-way-sync](H:/Learnings/tequity-two-way-sync). It currently contains only the Git directory.

I suggest this small structure:

```text
tequity-two-way-sync/
├── README.md
├── reference/
│   └── problem-statement.html
├── docs/
│   ├── requirements.md
│   ├── questions-and-assumptions.md
│   ├── decisions.md
│   ├── task-list.md
│   ├── design.md
│   └── walkthrough.md
└── ai-chats/
    └── README.md
```

| File or folder | What we’ll keep there |
|---|---|
| `README.md` | Project purpose, current stage, and links to the documents. |
| `reference/problem-statement.html` | An unchanged copy of the original assignment. |
| `docs/requirements.md` | Agreed functional requirements, non-functional requirements, and scope exclusions. |
| `docs/questions-and-assumptions.md` | Open questions, provisional assumptions, confirmed answers, and consequences if assumptions change. |
| `docs/decisions.md` | Decisions we make together, with their reasons. This records outcomes, not a replacement for the full chats. |
| `docs/task-list.md` | Work to do, in progress, and completed. |
| `docs/design.md` | The eventual submission document, following the assignment’s required outline. |
| `docs/walkthrough.md` | Notes for the ten-minute assessment presentation. |
| `ai-chats/` | Full, unedited conversation exports. Its README explains how they are collected. |

**For now, we would populate only the source material and requirements-stage documents.** The design and walkthrough can be created when we reach those stages. If we decide to write the optional demo later, we’ll add its code structure then.

This keeps the original assignment, our evolving understanding, and the final submission easy to distinguish. Does this structure fit how you want to work?

---

## Turn 03

### User

Before we move to assumptions in our functional requirements  what is Out-of-order webhooks, Sync loops and Outage recovery 


### Assistant

These three describe situations where simply copying incoming data to the other system can go wrong.

**1. Out-of-order webhooks**

Salesforce edits happen in one order, but their notifications reach us in a different order.

For example:

| Time | What happens |
|---|---|
| 10:00:00 | A salesperson changes a phone number to **111**. |
| 10:00:05 | They change it again to **222**. |
| 10:00:06 | Our portal receives the notification for **222**. |
| 10:00:10 | Our portal receives the delayed notification for **111**. |

If we blindly apply whichever notification arrives last, the portal ends up showing **111**, although the later Salesforce edit was **222**.

The requirement is to distinguish **when an edit happened** from **when its notification arrived**. The older edit still belongs in history, but arriving late should not automatically make it current.

**2. Sync loops**

A change we send to Salesforce can produce a webhook back to us.

For example:

1. A finance user changes the city to **Noida** in the portal.
2. We send that change to Salesforce.
3. Salesforce updates its record and sends us a webhook saying “city changed to Noida.”
4. We mistakenly treat that notification as a fresh change to send to Salesforce.
5. Salesforce sends another webhook, and the exchange repeats.

That is a **sync loop**: the systems keep reacting to their own synchronized changes.

The returning webhook itself is normal. The requirement is that it must not trigger endless repeated updates or incorrectly appear as a series of new user edits.

**3. Outage recovery**

This is bringing the two systems back into sync after communication has been unavailable.

The assignment gives us a **six-hour Salesforce API outage**, with two separate problems:

| Direction | What can happen during the outage | What recovery must address |
|---|---|---|
| Portal → Salesforce | Finance users make changes, but our calls cannot reach Salesforce. | Those pending changes must remain available and eventually synchronize—even if our process restarts. |
| Salesforce → Portal | Salesforce changes occur, but their webhooks never reach us. | We need to establish whether those missed changes and their history can be recovered. The brief does not guarantee that capability. |

After connectivity returns, new edits may continue while we catch up. Our outgoing calls must still stay within **100 requests per second, including retries**.

The **30-second sync requirement applies during normal operation**. Catching up after the outage has a separate recovery time that the assessment asks us to calculate.

The distinction is: **out-of-order means a notification arrives late; a sync loop means a change keeps circulating; outage recovery deals with accumulated work and potentially missing notifications.**

---

## Turn 04

### User

lets update the docs folder little bit currenlty its not showing all the requiremnts  properly like&#x20;
we need to include overall architecture Diagram , Sequence diagrams for inbound outbound sync,
postgres er diagrams
datagbgase table and definations and indexes
api and sample payloads
event workflow
conflict rules and resolutions
retry and failures
rate limiting
outage recovery
monitering&#x20;
lets keep this all in proper artifact  md files


### Assistant · progress

I’ll add Markdown files for those topics and link them from a docs index. I’ll capture the requirements in each file and leave design choices open for our discussion.

### Assistant

I updated the [docs index](H:/Learnings/tequity-two-way-sync/docs/README.md) and verified that all 18 links open the intended Markdown files. Each requested topic now has a dedicated place in the project.

| Area | Artifacts |
|---|---|
| Architecture and sync paths | [Overall architecture diagram](H:/Learnings/tequity-two-way-sync/docs/architecture.md), [inbound sequence diagram](H:/Learnings/tequity-two-way-sync/docs/inbound-sync.md), [outbound sequence diagram](H:/Learnings/tequity-two-way-sync/docs/outbound-sync.md) |
| PostgreSQL | [ER diagram](H:/Learnings/tequity-two-way-sync/docs/postgres-er-diagram.md), [table definitions, constraints and indexes](H:/Learnings/tequity-two-way-sync/docs/database-schema.md) |
| Interfaces and behavior | [API contracts and sample payloads](H:/Learnings/tequity-two-way-sync/docs/api-contracts.md), [event workflow](H:/Learnings/tequity-two-way-sync/docs/event-workflow.md), [conflict rules and resolution](H:/Learnings/tequity-two-way-sync/docs/conflict-resolution.md) |
| Reliability and operations | [Retries and failures](H:/Learnings/tequity-two-way-sync/docs/retries-and-failures.md), [rate limiting](H:/Learnings/tequity-two-way-sync/docs/rate-limiting.md), [outage recovery](H:/Learnings/tequity-two-way-sync/docs/outage-recovery.md), [monitoring and alerts](H:/Learnings/tequity-two-way-sync/docs/monitoring.md) |

For our current discussion, start with [requirements](H:/Learnings/tequity-two-way-sync/docs/requirements.md) and [open questions and assumptions](H:/Learnings/tequity-two-way-sync/docs/questions-and-assumptions.md). The diagram files describe what each diagram must show. The diagrams, schema and resolution rules are still open for us to develop together.

---

## Turn 05

### User

give the number from 01 ,02 so it will be easy to follow through


### Assistant · progress

I’ll number the docs in reading order, starting with `01-requirements.md`, and update the index links.

### Assistant

Numbered all 18 documents from `01` through `18` in the existing reading order. Start with [01 Requirements](H:/Learnings/tequity-two-way-sync/docs/01-requirements.md), followed by [02 Questions and assumptions](H:/Learnings/tequity-two-way-sync/docs/02-questions-and-assumptions.md).

The [docs index](H:/Learnings/tequity-two-way-sync/docs/README.md) lists the full sequence, and all 18 links are verified.

---

## Turn 06

### User

let start with final requirements functional and non functional once we agree on that we will add those 01 requirments.md file


### Assistant

Here’s the requirements draft I’d use for our review. We’ll update `01-requirements.md` once we agree on the wording.

**Functional requirements — what the sync must do**

| ID | Requirement |
|---|---|
| FR-01 | **Sync the specified records and fields.** For a customer, sync name, status and owner. For a contact, sync full name, phone, email, city, owner and the customer the contact belongs to. |
| FR-02 | **Support creates and updates in both directions.** A customer or contact created in either system must appear in the other. An update to an existing record must affect the corresponding record on the other side. |
| FR-03 | **Preserve edits to different fields.** If one person changes a contact’s phone and another changes its city, both changes must survive. This applies whether the users edit on the same side or opposite sides. |
| FR-04 | **Resolve edits to the same field.** When two users change the same field, both systems must converge on one current value. We must be able to explain why that value is current. |
| FR-05 | **Keep field history.** Retain earlier field values, who made each edit and when. This includes an edit that loses a conflict or arrives after a later edit. |
| FR-06 | **Handle duplicate webhooks.** If Salesforce delivers one edit twice, the portal must apply its business effect once and count it as one edit in the field history. |
| FR-07 | **Handle out-of-order webhooks.** A delayed phone edit must not replace a newer phone value merely because it arrived last. A delayed city edit must still take effect if the only later edit changed the phone. |
| FR-08 | **Prevent sync loops.** When Salesforce sends a webhook for an update the portal sent, that notification must not start another round of writes for the same edit. |
| FR-09 | **Recover from interrupted sync.** Retain pending portal changes when Salesforce is unreachable or asks us to slow down, then resume delivery. Recovery must also address Salesforce edits whose webhooks never arrive. |

**Non-functional requirements — the guarantees the sync must meet**

| ID | Requirement |
|---|---|
| NFR-01 | **Visibility within 30 seconds.** While both systems are up, a create or update on either side must be visible on the other within **30 seconds in the worst case**. Everyday sync should be faster. |
| NFR-02 | **Production scale of 5 million records.** This is the total number of customers and contacts combined. Peak and quiet-hour edit rates are unspecified and will need separate workload assumptions. |
| NFR-03 | **At most 100 outbound Salesforce API requests per second.** Retries count toward the cap. Incoming webhooks are outside it. If Salesforce requests a lower rate, we must slow down and retain the work. |
| NFR-04 | **Durability across restarts.** Pending Salesforce calls must survive a restart of our own process, including a restart while Salesforce is still unreachable. |
| NFR-05 | **Recovery after a six-hour Salesforce API outage.** Once connectivity returns, drain the backlog as fast as the allowed rate permits. Catch-up has a separate target from normal sync. The assessment requires us to calculate it in minutes using our assumed workload. |

**Fixed constraints and scope.** The portal stores its copy in PostgreSQL. Salesforce owns its database. Salesforce calls our HTTPS webhook, and the portal calls Salesforce’s HTTPS record API for creates and updates. The brief excludes deletes, Salesforce login screens, a visual UI, a second region and load testing against real Salesforce. Selecting three monitoring metrics and alert thresholds is a required *design deliverable*.

Two details matter before we agree:

1. **City belongs to the contact in this draft.** The story mentions “billing city,” but the explicit field list places city on the contact, and the sample portal edit does too. I’d follow those two pieces of evidence.
2. **Full history is required, but recovery depends on what Salesforce retains.** Suppose a phone changes from `111` to `222` to `333` during the outage and both webhooks are lost. Reading `333` afterward can restore the current value. Recovering `222`, its actor and its time requires access to the missed edit. The brief leaves that capability open.

Do you agree with this baseline, including contact-level city and the distinction between **required history** and **the open question of how much history Salesforce can return**?

---

## Turn 07

### User

The file structure looks to much I changed it with less files you can check for strucutre now&#x20;
On **01-requirements.md**  , we will keep all the functional requirement. Non-functional requirement, scale and constraints out of scope requirements. Also like business problems, we will keep in requirement dot md.&#x20;
**02-assumptions-and-questions.md**  we will write the questions which we need to ask for the clients. We will add missing technical information, assumption we made based on this, reasoning behind the assumption, also impact on the design if assumption are incorrect. We will keep that in the second file.
**03-system-design.md**   we will write all the HLD and LLD things. We will discuss this in deep after that.
**04-data-model.md**  we will write database level designs like their ER models, schemas, relationship indexes, transaction, all these things we will write.
**05-api-contracts.md**  we will add communication interfaces, APIs, webhooks, contract, Salesforce record API, request and response payloads, validations, error code, error handling, status code, all these things we will add in API contracts.
**06-design-decisions.md** we will add architecture decision records. We will reason for selecting any approach, reason for rejecting any approach or other alternatives, trade-offs. We will write in this file.
And **07-walkthrough.md**   we will represent our plan. So this is the changes we have did. And all this information we are going to add in those files




### Assistant · progress

I’ll check the current files against your seven-document structure and see where the requirements draft belongs.

### Assistant

I checked the project. All seven files are present with the names you specified. The [docs index](H:/Learnings/tequity-two-way-sync/docs/README.md) still referenced the old 18-file structure, so I updated it to describe the scope you set for each document and verified all seven links.

The distinction between the first two files will help our review. For example, **preserving every field edit with its actor and time** belongs in [01 Requirements](H:/Learnings/tequity-two-way-sync/docs/01-requirements.md) as a business requirement. **Whether Salesforce can return missed edits after an outage** belongs in [02 Assumptions and questions](H:/Learnings/tequity-two-way-sync/docs/02-assumptions-and-questions.md), along with the impact if it can return only the latest value.

Only the index changed. The seven documents are empty, and the requirements draft is still in this chat for us to agree on before adding it to `01-requirements.md`.

---

## Turn 08

### User

what can be the out of scope requirements


### Assistant

For `01-requirements.md`, I’d use **Out of scope** for the boundaries the assessment explicitly sets. These are the six I’d include:

| Out of scope | What that means for this assessment |
|---|---|
| **Deleting records** | Sync covers customer and contact **creates and updates**. Propagating a deletion from either system is outside scope. |
| **Building a visual UI** | Sales and operations staff already use Salesforce and the portal. We describe what users should see after a sync or conflict, without building screens. |
| **Building Salesforce login screens** | The exclusion is specifically about login screens. Questions about how the two systems authenticate HTTPS calls still belong in the API discussion. |
| **Deploying to a second region** | Multi-region deployment and failover are outside scope. Surviving a process restart and recovering after a six-hour Salesforce API outage are still required. |
| **Load testing against real Salesforce** | The design must account for five million records and the 100-request-per-second cap. Any optional demo uses a fake Salesforce service. |
| **Delivering a production-ready service** | The required technical deliverable is a buildable design document. A working demo is optional. |

I’d also put the **data boundary** alongside the field list: only customers, contacts, and their explicitly listed business fields are in scope. That still allows us to discuss sync metadata such as event IDs, actors, and timestamps.

I’d keep **initial synchronization of the five million existing records** in `02-assumptions-and-questions.md` as an open question. The brief gives us the production volume but never says whether the two copies start aligned. Declaring the initial import out of scope now would turn an unanswered client question into a decision.

---

## Turn 09

### User

Okay lts Create Final `01-requirements.md`   with Problem statement short , functional and non funcational requirements, constraints acceptance criteria out-of-scope and any other details which is need you can add in easy to understand will review that and udpate if needed next


### Assistant · progress

I’ll write the requirements in `01-requirements.md` and include acceptance criteria for normal sync, conflicting edits, and outage recovery so you can review the expected behavior.

### Assistant

[01-requirements.md](H:/Learnings/tequity-two-way-sync/docs/01-requirements.md) is ready for review. It covers the business problem, supported fields, production scale, functional and non-functional requirements, constraints, acceptance criteria, and scope exclusions.

The acceptance criteria use concrete scenarios, including two users editing the same phone number, a webhook arriving twice, and a restart during the six-hour outage.

Two points are flagged for review: the document assigns **city to contacts** based on the explicit field list, and it keeps **complete edit history** as a requirement while identifying Salesforce’s ability to return missed edits as an open dependency.

---

## Turn 10

### User

so we will be having two tables you can say customer and contact and how we will create realtionship between them ?


### Assistant

Yes. **Customer** and **contact** are the two business entities. Their relationship is **one-to-many**: one customer can have several contacts, and each contact belongs to one customer.

In PostgreSQL, `customers.id` is the **primary key** that identifies a customer. We put a **foreign key** called `customer_id` on `contacts` that references `customers.id`. Each contact also has its own primary key, `contacts.id`.

| Contact ID | Full name | Customer ID |
|---|---|---|
| 101 | Priya Shah | 42 |
| 102 | Arjun Rao | 42 |

If customer `42` is Acme, both Priya and Arjun are contacts for Acme. The foreign key ensures that customer `42` exists. A customer can also exist with zero contacts, so creating Acme before adding anyone works naturally.

One detail to confirm later is whether a contact can **temporarily exist without a customer**, for example if its webhook arrives before the customer’s webhook. The brief describes each contact as belonging to a customer, so I’d treat that relationship as required in the business model and discuss delivery order separately.

These are the two **business tables**. We can decide what additional storage the sync needs for edit history and pending work when we discuss the data model.

---

## Turn 11

### User

> The narrative mentions correcting a billing city, but the explicit field list includes city only on contacts, not customers.

the requirements.md file looks good as of now , We can move to the second file that is assumptions and questions. Also I have added a annotation about your doubt about billing city but changing the city. Here you can reference billing city and city should be the same. And you should add this in assumption and question part as well. And in 2nd file we will include questions for the clients. Missing technical information and assumption we will be making and reason behind those assumptions. And the impact on the design if assumptions are incorrect
this also should be on easy to understand terms&#x20;



### Assistant · progress

I’ll write the client questions in `02-assumptions-and-questions.md`, with a working assumption, its reason, and what would change if it’s wrong. I’ll include your clarification that “billing city” and “city” refer to the same contact field.

### Assistant

Created [02-assumptions-and-questions.md](H:/Learnings/tequity-two-way-sync/docs/02-assumptions-and-questions.md) with 13 client questions. Each question includes a working assumption, the reason for it, and what would change if it proves incorrect.

:codex-annotation{index="1" id="84db71fa-4d0a-4222-be7c-b45680da9b9d"} Question 01 records our agreed interpretation: **“billing city” and “city” refer to the same field on the contact.** A finance user correcting the billing city updates that contact’s city.

Two assumptions deserve particular attention during review:

- **Question 09 — missed history.** Can the client retrieve every Salesforce edit after an outage? If a phone number changed twice, retrieving its final value alone cannot tell us the intermediate value or who entered it.
- **Question 10 — traffic.** I used **40 edits/second at peak and 4 in a quiet hour**, split evenly between Salesforce and the portal. These are provisional figures for the recovery calculation. The client’s measured rates should replace them when available.

---

## Turn 12

### User

have we using the assumptions and question presnet in the statement properly&#x20;

Put this section at the top of your design document. These are silent in the brief, so they need an assumption or a question:

- How many edits per second happen at peak, and how many in a quiet hour?
- Does a webhook carry changed fields only, or the whole record?
- Can we ask Salesforce for records that changed during the 6 hours, or are those changes gone unless we already have them?
- When two portal users edit the same field, what does the other user see, and what do we send Salesforce?
- What do we trust for order on a portal edit, given that the sample has no time field?

Add any other question that would change the design. A question you do not have time to answer is still worth writing down.


### Assistant · progress

I’ll check each of the five questions against the assumptions file and the top of the design document, then fix any gaps.

### Assistant

All five questions were covered in the assumptions file. The gap was **placement**: the brief asks for them at the top of the design document, and that file was empty. I added a short opening section there and linked it to the detailed client questions. [System design](docs/03-system-design.md) · [Assumptions and questions](docs/02-assumptions-and-questions.md)

| Brief question | Where | What we currently assume |
|---|---|---|
| Peak and quiet edit rates | Q10 | **40 edits/second at peak and 4 edits/second during a quiet hour**, combined across both systems and split equally. These figures are provisional. |
| Changed fields or full webhook? | Q04 | A webhook carries changed fields. If it carries a full record, we need a reliable way to tell which fields the user actually edited. |
| What can we recover after six hours? | Q09 | We ask whether Salesforce can list changed records **and** return individual edits. A list with current values can restore the latest phone number. Recovering an intermediate number, its editor and its time requires edit history. |
| Two portal users change the same field | Q06 | If one user saves Noida and the next saves Pune, our working rule is that both users see Pune on refresh, Salesforce receives Pune, and history retains both saves. The client may prefer to warn the second user or reject a stale save. |
| What determines portal edit order? | Q05 | We propose `savedAt`, recorded by the portal server when a save succeeds. Salesforce supplies `occurredAt`. Equal timestamps and differences between the two clocks remain open questions. |

**Q09 is the most important one to confirm with the client.** Access to missed edit history determines whether we can meet the requirement to preserve every change during an outage.

---

## Turn 13

### User

give this questions more priority and add extra only if its important according to you otherwise we can keep those mention only as written in problem statement


### Assistant · progress

I’ll put the brief’s five questions first in both documents and keep extra questions only where the answer changes whether sync can meet a requirement.

### Assistant

The assessment’s five questions now come first as **Q01–Q05**, in their original wording and order. Each has a working assumption, the reason for it, and what changes if it’s wrong. The [assumptions file](H:/Learnings/tequity-two-way-sync/docs/02-assumptions-and-questions.md) and the opening of the [design document](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md) use the same numbering.

I kept two additional client questions because their answers materially change the work:

- **Q06. Are the five million existing records already matched?** If they are, we can focus on new edits. If they aren’t, identifying which records belong together becomes a separate task.
- **Q07. Can we identify a repeated webhook and recognize one caused by our own update?** The first affects whether history counts an edit twice. The second affects whether updates loop between systems.

“Billing city” and “city” remain documented as the same contact field under **Agreed field meaning**.

---

## Turn 14

### User

I cleared the design document as its content data of assumptions file which is not needed
the rest looks good also we will may come back to this file if we need to add any assumptions in between&#x20;
now lets move to 3rd file which will contain most important information&#x20;
about HLDD and relevent LLD
We will include risk-based sub-problem breakdowns and implementation order, a high-level architecture diagram, component responsibilities, network boundaries, inbound and outbound synchronization sequence diagram, conflict resolution idempotency and relevant ordering, loop prevention, retries and failures handling, rate limiting, outage recovery and calculation, monitoring and alerting, out of scope items. All the things we will be including in this, but we will not jump and like implement all this. I want you to, we will start with a simple system and we will build it complex in steps and like achieve all our non-functional requirement. But for the first step we will build a system, very simple one, which will complete our functional requirement
in this way we will understand the system growth better way&#x20;
we will use mermaid for architectue Diagram starting from simple to complext in steps



### Assistant · progress

I’ll check the cleared design file and the agreed requirements, then write Step 1 around one contact edit traveling in each direction. I’ll make clear which behaviors that simple design can already cover and which need another step.

### Assistant

Added **Step 1** to [03-system-design.md](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md). It starts with one portal application and PostgreSQL on our side. Three Mermaid diagrams show the system boundary, a Salesforce phone edit arriving at the portal, and a portal city edit reaching Salesforce.

The first design choice to review is **what “save succeeded” means**. When finance saves *Noida*, the portal records the city, who changed it, and the pending Salesforce update in one database transaction. The user can then see the saved city in the portal. If the application restarts before contacting Salesforce, it can still find the work it owes. This is why even the simple version stores pending changes.

The document also proposes what should happen when edits conflict, arrive late, repeat, or return as webhooks. These are design rules for review. The 30-second deadline, rate limit, and six-hour recovery time still need to be validated in later steps. The existing [assumptions file](H:/Learnings/tequity-two-way-sync/docs/02-assumptions-and-questions.md) remains the reference for the client questions.

---

## Turn 15

### User

its fine but lets do some changes as we need to track the levels of progress clear the design as of now I want to follow a proper structure for our system-design.md file based on the problem statement.
Let's maintain the following sections in the same order:
System Design\
1\. Assumptions and Open Questions\
\
2\. Systems and Communication\
\
2.1 System Context Diagram\
\
2.2 High-Level Architecture\
\
2.3 Component Responsibilities\
\
2.4 Network Boundaries\
\
3\. Subproblem Breakdown and Build Order\
\
4\. Data Storage\
\
5\. Inbound Synchronization\
\
6\. Outbound Synchronization\
\
7\. Conflict Resolution\
\
8\. Duplicate and Out-of-Order Events\
\
9\. Synchronization Loop Prevention\
\
10\. Outage and Recovery Calculations\
\
11\. Monitoring and Alerting\
\
12\. Out of Scope
For now, just prepare this structure in the system design file. Don't fill all the sections immediately.
As we move forward, we will discuss each topic.

So while working on the system-design.md file, I want to start with a very simple architecture and we will introduce complexity as we discuss and solve each problem.
Let's follow this approach:
Level 1  System Context Diagram: Start with a basic Mermaid diagram showing the Sales user, Salesforce, portal, Finance and Customer Success users, and two-way communication using webhooks and REST APIs. We will keep this diagram as it represents the overall business flow. no DB no Cache no kafka or workers etc
Level 2  High-Level Architecture: As we discuss the requirements, we will gradually introduce components like APIs, databases, workers, queues, or any other infrastructure based on our decisions. We will keep updating the same diagram instead of creating a new diagram every time.
Level 3  Detailed Sequence Diagrams: Create separate sequence diagrams for inbound sync, outbound sync, conflict resolution, retry handling, outage recovery, and other scenarios wherever required.
I don't want to introduce all the complexity at once. First, we will understand the simple flow, identify the problems with it, discuss possible solutions and their trade-offs, and then improve our architecture step by step.

We don't need to maintain older versions of the same diagram in the document because Git commits will already maintain our design evolution. Any important architectural decisions and rejected alternatives should be documented in the design-decisions.md file.

Also, don't introduce any new component just because it is commonly used in distributed systems. First, let's understand what problem it solves, whether we actually need it, and whether there is a simpler alternative.

Let's keep our architecture simple, scalable, reliable, and maintainable without overengineering it.





### Assistant · progress

I’ll replace the current design with your exact section order and add only the Level 1 context diagram under 2.1.

### Assistant

Replaced the previous draft in [03-system-design.md](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md) with your 12 sections and four subsections in the requested order.

Only **2.1 System Context Diagram** is populated. Its Mermaid diagram shows the Sales user working in Salesforce, Finance and Customer Success users working in the portal, and both communication paths: Salesforce sends webhooks to the portal, and the portal calls Salesforce’s REST API to create or update records.

**2.2 High-Level Architecture** is ready for Level 2. As we agree on each design choice, we’ll update that diagram in place and capture the trade-offs in [06-design-decisions.md](H:/Learnings/tequity-two-way-sync/docs/06-design-decisions.md).

---

## Turn 16

### User

add summarize version of Assumptions and Open Questions in system design file 


### Assistant · progress

I’ll add a short summary under section 1 and link to the full assumptions file for the reasoning and impact.

### Assistant

Added a summary to [Section 1 of the system design](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md:3). It leads with the assessment’s five questions and their working assumptions, then briefly covers record matching, webhook identification, and the agreed meaning of “billing city.” The section links to the full assumptions file for the reasoning and impact.

---

## Turn 17

### User

small change on context diagram keep the finance user and  customer success user at same as both have same work ?
can we do that or they have any other work correct me if I am wrong


### Assistant · progress

I’ll group Finance and Customer Success under one portal-user label because they use the same sync path in this assessment.

### Assistant

Yes. Finance and Customer Success can share one actor in the [context diagram](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md). Both use the portal to create and update records, and the brief gives them the same role in the sync flow. Their broader job duties or permissions may differ.

I combined them into **Portal user (Finance or Customer Success)** with one arrow to the portal.

---

## Turn 18

### User

Let's suppose we have a basic system context diagram right now where Salesforce communicate with our portal using webhooks and our portal communicate with Salesforce using REST API. Now let's assume we implement this simple flow directly without any additional infrastructure. What problems and challenges we will face with this approach based on the given problem statement? Let's identify all the smaller problems, their dependencies and which one we should solve first. For now, don't suggest a complete solution architecture or modify anything. Let's discuss the problems, small problems and how we, which one we should first and how to solve this


### Assistant

I’d start with **what counts as one edit to one field**. Suppose Sales changes a contact’s phone and Finance changes the same contact’s city. Both API calls could succeed, and we could still lose the phone change if the portal sends an older copy of the whole contact along with the new city. That failure can happen with **one contact, two users, and no outage**. Scale is a later problem.

There’s also one question I’d ask the client **immediately**, even though we’ll design recovery later: *after six hours of missed webhooks, can Salesforce return each individual edit with its value, actor, and time?* If a phone changed from `111` to `222` to `333`, reading `333` restores the current value. It cannot tell us who entered `222` or when. That answer sets a limit on what any design can guarantee.

Here’s the order I’d use to work through the smaller problems. The last column gives us a way to settle each one before choosing components.

| Order | What can go wrong in the direct flow? | Dependency and first check |
|---|---|---|
| **1. Identify the record and the edit** | An existing contact might be matched to the wrong record. A new portal contact may have no Salesforce ID yet. Its customer might not have arrived. An omitted phone field could also be mistaken for a request to clear it. | Start with one matched contact and a known customer. Trace one city edit and identify the record, changed field, new value, actor, source and time. Then repeat for a new contact. |
| **2. Preserve independent edits and their history** | A phone update and a city update can overwrite each other. Even when the final values look right, we can lose who made an earlier edit. This can happen between systems or between two portal users saving forms. | Depends on knowing which fields each person edited. Start both users from the same record, change different fields, and check that both values **and both history entries** survive. |
| **3. Decide which value is current** | Two users can edit the same field. Salesforce can deliver the earlier edit last. Arrival time alone gives the wrong answer, and equal timestamps leave the winner unclear. | Depends on edit identity and history. Walk through two phone edits in reverse delivery order. Agree on the winning value, what both users see, what Salesforce receives, and what happens on a tie. |
| **4. Distinguish a duplicate, an echo, and a genuine edit** | A repeated webhook can create a second history entry. A webhook caused by our own write can start a loop. Two users can also legitimately enter the same value, so comparing values alone can suppress a real edit. | Depends on identifying individual edits. Trace all three cases separately. Confirm whether Salesforce gives us a stable event ID on redelivery and a way to recognize our own write. |
| **5. Handle partial success and retries** | A portal save can succeed just before our process stops. Salesforce can create a contact just before its reply is lost. An inbound edit can be stored just before our acknowledgement is lost. Each leaves a different party unsure what happened. | Depends on the duplicate and ordering rules. For each interruption, ask **what has already succeeded, what is still owed, and what is safe to repeat?** Also distinguish a temporary failure from invalid data that needs correction. |
| **6. Run within the time and request limits** | Even with both systems up, a slow webhook or a burst of portal edits can break the **30-second worst case**. Retries consume part of the **100 outbound requests/second**. Incoming webhooks are outside that cap. | Depends on knowing how many calls an edit and its retries need. At our provisional peak of 40 edits/second split equally, start with **20 new portal edits/second** and account for the remaining traffic and delays before claiming the deadline is achievable. |
| **7. Recover after six hours** | We can have both **known portal edits still to send** and **unknown Salesforce edits we never received**. Meanwhile, users keep editing. An older pending send could overwrite a newer change during catch-up. | Depends on the Salesforce history answer, conflict rules, safe retries and available capacity. Work through each direction separately, then calculate drain time using the capacity left after live traffic and retries. |
| **8. Detect when sync is falling behind** | Both applications can appear healthy while changes are late, repeatedly rejected or missing from recovery. A successful API call alone cannot establish that the copies agree. | Once success and failure are defined, choose the three measurements and alert thresholds the assessment asks for. |

**For our first design discussion, I’d stop at this example:** Both systems show phone `111` and city `Delhi`. Sales saves phone `222`. Before that webhook arrives, Finance opens its existing copy and saves city `Noida`. **What exactly did Finance change?** Only the city. The expected result is `222` and `Noida` on both sides, with one history entry for each user’s edit.

That gives us the first decision to make together: **can each incoming edit reliably tell us which fields the user changed?** The sample payload suggests yes. Once we agree on that contract, we can take the same example and change just one detail—have both users edit the phone—to discuss conflict resolution.

---

## Turn 19

### User

Yes we should only send  those payload which need to be change 
you know what lets design ou high level architecuture 
lets keep it very simple using react Frontend , nodejs tyrpscript backend, postgres and salesforce 
then we will discuss what compont we need to add like queue or cache or worker anything to scale it
but before adding any component we will first check what problem its solves and what new problem can be introduced after adding that component 
and can be okay with that problem or not 



### Assistant · progress

I’ll add the four-component architecture to section 2.2 and record the changed-fields rule for updates. I’ll also capture the trade-off of calling Salesforce directly so we have a concrete starting point for the next discussion.

### Assistant

Added our **Level 2 — High-Level Architecture** to [03-system-design.md](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md).

```mermaid
flowchart LR
    subgraph Portal["Tequity Portal"]
        UI["React Frontend"] -->|HTTPS| API["Node.js + TypeScript"]
        API <-->|Read / Write| DB[(PostgreSQL)]
    end
    SF["Salesforce"] -->|HTTPS Webhooks| API
    API -->|REST API| SF
```

We have also recorded two decisions in [06-design-decisions.md](H:/Learnings/tequity-two-way-sync/docs/06-design-decisions.md).

- Send only changed business fields during updates.
- Start with a single backend handling both synchronization directions.

For every additional component, we'll evaluate four questions:

1. What specific problem does it solve?
2. Can our existing components solve that problem more simply?
3. What new problems and operational costs does it introduce?
4. Are those trade-offs acceptable for our requirements?

**The first problem I would challenge this architecture with is partial failure.**

Suppose a finance user updates a contact's city.

1. React sends the update to our backend.
2. The backend successfully updates PostgreSQL.
3. The backend crashes before calling Salesforce.

PostgreSQL now contains the new city, Salesforce contains the old city, and our backend may have forgotten that it owes Salesforce an update.

This can happen with a single user and a single request. It directly affects our durability and synchronization requirements.

I suggest we discuss this problem first, exploring what we can achieve with our existing four components before introducing additional infrastructure.

---

## Turn 20

### User

Okay lets discuss how we can solve this partial failure problem using our existing components first. What are the possible approaches and their trade-offs? Don't update the docs yet.


### Assistant

Let's take our existing architecture and concentrate on the **portal-to-Salesforce flow**, because that's where our partial failure scenario occurs.

We currently have four components:

```mermaid
flowchart LR
    UI[React Frontend] --> API[Node.js Backend]
    API <-->|Read / Write| DB[(PostgreSQL)]
    API <-->|REST API / Webhooks| SF[Salesforce]
```

## 1. Understanding the problem

Suppose a finance user changes the city from Delhi to Noida.

```mermaid
sequenceDiagram
    participant UI as React
    participant API as Node.js Backend
    participant DB as PostgreSQL
    participant SF as Salesforce

    UI->>API: Update city to Noida
    API->>DB: UPDATE city = Noida
    DB-->>API: Success
    Note over API: Backend crashes here
    API--xSF: Update never sent
```

Our system ends up in the following state:

| System | City |
|---|---|
| PostgreSQL | Noida |
| Salesforce | Delhi |

The bigger problem is that after restarting, our backend has no reliable way to determine which changes still need synchronization.

In distributed systems, this is commonly called the **dual-write problem**. We are performing two independent writes, and either one can succeed while the other fails.

Let's explore our options using the existing components.

---

## 2. Approach 1 — Call Salesforce first

Instead of saving to PostgreSQL first, we reverse the order.

```mermaid
sequenceDiagram
    participant UI as React
    participant API as Backend
    participant SF as Salesforce
    participant DB as PostgreSQL

    UI->>API: Update city to Noida
    API->>SF: Update city to Noida
    SF-->>API: Success
    API->>DB: Update city to Noida
    DB-->>API: Success
    API-->>UI: Success
```

**Advantages**

- Very simple implementation.
- No additional tables or infrastructure.
- Salesforce failures can be communicated immediately to the user.

**Problems**

- What if Salesforce succeeds and PostgreSQL fails?
- What if our backend crashes after Salesforce accepts the update?
- What if Salesforce is unavailable for six hours?
- Portal users have to wait for Salesforce's response.

We have simply reversed the direction of the inconsistency.

**Verdict:** Reject. It also introduces a dependency on Salesforce availability for portal saves.

---

## 3. Approach 2 — Wrap everything inside a database transaction

This might be our first instinct as backend developers.

```sql
BEGIN;

UPDATE contacts
SET city = 'Noida'
WHERE id = 101;

-- Application calls Salesforce API here

COMMIT;
```

If Salesforce fails, we roll back the PostgreSQL transaction.

At first glance, this seems reasonable.

But consider this scenario:

```mermaid
sequenceDiagram
    participant API as Backend
    participant DB as PostgreSQL
    participant SF as Salesforce

    API->>DB: BEGIN
    API->>DB: Update city
    API->>SF: Update city
    SF-->>API: Success
    Note over API: Backend crashes
    Note over DB: Uncommitted transaction rolls back
```

Salesforce has already accepted the change. PostgreSQL rolls back its transaction.

A PostgreSQL transaction can guarantee atomicity for operations within PostgreSQL. It cannot roll back an independent Salesforce REST API call.

**Additional problems**

- Database transactions remain open while waiting for network calls.
- Row locks may block concurrent edits.
- Slow Salesforce responses consume database connections.
- Salesforce outages prevent successful portal saves.

**Verdict:** Reject. It introduces performance and availability problems without guaranteeing consistency across both systems.

---

## 4. Approach 3 — Add a sync status to existing tables

Now let's consider using PostgreSQL itself to remember pending work.

We add a few columns to our existing customer and contact tables.

For example, our `contacts` table could look like this:

| id | name | city | sync_status | last_synced_at |
|---|---|---|---|---|
| 101 | Rahul | Noida | PENDING | 10:00 |
| 102 | Priya | Mumbai | SYNCED | 10:05 |

Whenever a portal user updates a contact, we update the business data and sync status together.

```sql
UPDATE contacts
SET city = 'Noida',
    sync_status = 'PENDING'
WHERE id = 101;
```

The backend can then periodically check for pending records and send them to Salesforce.

```mermaid
sequenceDiagram
    participant UI as React
    participant API as Node.js Backend
    participant DB as PostgreSQL
    participant SF as Salesforce

    UI->>API: Update city to Noida
    API->>DB: Save city and mark PENDING
    DB-->>API: Success
    API-->>UI: Saved successfully

    Note over API: Backend restarts

    API->>DB: Find PENDING records
    DB-->>API: Contact 101
    API->>SF: Update contact
    SF-->>API: Success
    API->>DB: Mark SYNCED
```

This periodic check can initially run inside our existing Node.js application. We don't need another deployed service.

### What does this solve?

- Pending changes survive application restarts.
- Portal users can continue working during Salesforce outages.
- Portal saves can complete without waiting for Salesforce.
- We can retry failed synchronization attempts.

### What new problems does this introduce?

Imagine the following sequence:

| Time | Operation | Sync status |
|---|---|---|
| 10:00 | Finance changes city to Noida | PENDING |
| 10:01 | Finance changes phone to 222 | PENDING |
| 10:02 | Finance changes city to Pune | PENDING |

Our contact row now contains the latest values.

But how do we know:

- Which fields actually changed?
- Who made each change?
- What happened to the earlier city value, Noida?
- Which changes have already been sent?

There is another subtle concurrency problem.

1. Backend reads a pending contact with city Noida.
2. Backend sends Noida to Salesforce.
3. Meanwhile, another user changes the city to Pune.
4. Salesforce confirms the previous Noida update.
5. Backend marks the contact as `SYNCED`.

Now Pune may never be synchronized.

We could address this using version numbers, changed-field tracking and separate history records, but the implementation becomes more complicated.

**Verdict:** A reasonable approach for simpler synchronization requirements. Our field-level tracking, concurrency and history requirements make it less attractive.

---

## 5. Approach 4 — Transactional Outbox Pattern

This is the approach I would recommend we explore further.

We introduce **one additional table inside our existing PostgreSQL database** to record pending synchronization work.

Whenever a portal user makes an edit, we perform two writes inside the same PostgreSQL transaction.

1. Update the business record.
2. Insert a record describing what needs to be sent to Salesforce.

Both writes succeed together or fail together.

### Example

**Contacts table**

| id | name | city | phone |
|---|---|---|---|
| 101 | Rahul | Noida | 111 |

**Sync outbox table**

| id | record_id | operation | changed_fields | status |
|---|---|---|---|---|
| evt_101 | 101 | UPDATE | `{"city":"Noida"}` | PENDING |
| evt_102 | 102 | UPDATE | `{"phone":"222"}` | PENDING |

These are illustrative columns. We can finalize the schema later.

The database operation would conceptually look like this:

```sql
BEGIN;

UPDATE contacts
SET city = 'Noida'
WHERE id = 101;

INSERT INTO sync_outbox (
    event_id,
    record_id,
    operation,
    changed_fields,
    status
)
VALUES (
    'evt_101',
    101,
    'UPDATE',
    '{"city":"Noida"}',
    'PENDING'
);

COMMIT;
```

Our required edit history can also be written within this transaction. History and pending synchronization work have different purposes and may have different retention requirements.

### How our system would work

```mermaid
sequenceDiagram
    participant UI as React
    participant API as Node.js Backend
    participant DB as PostgreSQL
    participant SF as Salesforce

    UI->>API: Update city to Noida

    rect rgb(220,240,225)
        API->>DB: BEGIN
        API->>DB: Update contact
        API->>DB: Insert edit history
        API->>DB: Insert pending outbox event
        API->>DB: COMMIT
    end

    DB-->>API: Success
    API-->>UI: Saved successfully

    Note over API: Background processing in same application

    API->>DB: Fetch pending events
    DB-->>API: evt_101
    API->>SF: Update city to Noida
    SF-->>API: Success
    API->>DB: Mark evt_101 completed
```

We still have our existing four components. The background processing is a responsibility within our Node.js application.

### What happens if something fails?

| Failure scenario | Outcome |
|---|---|
| Backend crashes before transaction commits | PostgreSQL rolls back the transaction. |
| Backend crashes after transaction commits | Business data and pending event are safely stored. |
| Salesforce is unavailable | Event remains pending for another attempt. |
| Backend restarts | It can resume processing pending events. |
| Salesforce requests throttling | Pending events remain available until sending can resume. |
| Salesforce succeeds but backend crashes before marking completion | The event may be sent again. This requires additional handling. |

### What problems does this approach solve?

- Reliable recording of pending changes.
- Atomicity between a local business update and its pending synchronization work.
- Application restart recovery.
- Independence of portal save availability from Salesforce.
- Tracking individual changes instead of only the latest record state.
- A foundation for controlled retries and rate limiting.

### What new problems does it introduce?

- An additional database table.
- Periodic database reads to discover pending events.
- Outbox table growth and cleanup.
- Potential duplicate API calls after failures.
- Ordering between multiple pending changes.
- Coordination if multiple backend instances process the same events.
- A small delay between saving and synchronizing.

These are manageable problems, but we should explicitly evaluate them one by one.

---

## 6. Comparison of our approaches

| Criteria | Salesforce first | DB transaction with API call | Sync status column | Transactional outbox |
|---|---|---|---|---|
| Implementation simplicity | High | High | Medium | Medium |
| Independent portal saves during outage | ❌ | ❌ | ✅ | ✅ |
| Durable pending work | ❌ | ❌ | ✅ | ✅ |
| Individual edit tracking | ❌ | ❌ | Limited | ✅ |
| Supports field-level changes | Possible | Possible | Requires extra tracking | ✅ |
| Avoids long database transactions | ✅ | ❌ | ✅ | ✅ |
| Supports controlled retries | Limited | Limited | ✅ | ✅ |
| Prevents duplicate API calls automatically | ❌ | ❌ | ❌ | ❌ |
| Requires new infrastructure | No | No | No | No |
| Suitability for our requirements | Low | Low | Moderate | High |

## 7. An important limitation of the outbox

Even with the transactional outbox, consider this:

```mermaid
sequenceDiagram
    participant API as Node.js Backend
    participant SF as Salesforce
    participant DB as PostgreSQL

    API->>DB: Fetch pending event
    API->>SF: Create customer
    SF-->>API: Customer created
    Note over API: Backend crashes before marking success
    API->>SF: Retry after restart
    Note over SF: Possible duplicate customer
```

This introduces our next problem, **idempotency** — ensuring that repeating the same operation does not produce an unintended additional effect.

The outbox guarantees durable recording of work. Delivery can happen more than once. We will need to handle that separately.

## My recommendation

I would choose the **Transactional Outbox Pattern with PostgreSQL and background processing inside our existing Node.js backend** as our starting point.

At our assumed scale of 20 outbound business edits per second, we have a reasonable basis for evaluating PostgreSQL-backed processing before introducing additional infrastructure.

However, there is one design question I want us to think through before finalizing it.

**We already need an edit history table because of our business requirements. Can we use that same table to track pending synchronization work instead of introducing a separate outbox table?**

Both approaches are possible. They have different trade-offs around performance, retention, responsibilities and future scalability. This is worth discussing before we finalize our first architectural decision.

---

## Turn 21

### User

creating new table looks better for me as we can clean this later in some periods but using the same table may add extra complexity to that code which I guess not a good idea 
what you think ?


### Assistant

I agree with your reasoning. I would also prefer a **separate outbox table**, especially considering our history preservation requirement.

The strongest argument is that both tables have different responsibilities and lifecycles.

| Aspect | Edit history table | Outbox table |
|---|---|---|
| Purpose | Record what happened | Track what needs to be synchronized |
| Data | Previous and new values, actor, timestamp | Payload, destination, delivery status, retry count |
| Operations | Primarily inserts and reads | Inserts, reads, updates and deletes |
| Retention | Long-term, according to business requirements | Temporary, until successful delivery and retention period |
| Consumers | Business users, auditing, investigation | Sync processing logic |
| Growth | Continuously grows with edits | Can be controlled through cleanup |

### Why combining them could create complexity

Suppose a user changes their city from Delhi to Noida.

If we use a single history table, we might eventually need columns like:

```text
edit_history
├── id
├── record_id
├── field_name
├── old_value
├── new_value
├── changed_by
├── changed_at
├── source
├── sync_status
├── retry_count
├── next_retry_at
├── last_error
└── processed_at
```

Now consider an inbound Salesforce webhook. We need to preserve its history, but ordinarily it doesn't require an outbound synchronization attempt. Several delivery-related columns become irrelevant for that entry.

Additionally, every retry would update a historical record, complicating an otherwise straightforward audit trail.

### With separate tables

```mermaid
flowchart TD
    A[Portal Edit] --> B[Node.js Backend]

    subgraph PG["PostgreSQL — Single Transaction"]
        C[(Customers / Contacts)]
        D[(Edit History)]
        E[(Sync Outbox)]
    end

    B -->|Update current value| C
    B -->|Preserve edit| D
    B -->|Record pending work| E

    E -->|Read pending events| F[Sync Processing]
    F -->|REST API| G[Salesforce]
```

The sync processing shown here remains inside our existing Node.js backend.

### What disadvantages are we accepting?

- One additional database table and its indexes.
- One additional insert per outbound edit.
- Some duplication of data between history and outbox.
- A cleanup mechanism for successfully processed events.

I consider these acceptable trade-offs for our requirements.

One important consideration regarding your cleanup suggestion is that we should only clean up successfully processed events after an agreed retention period. Pending, failed or uncertain events must remain available until resolved. We should also consider whether their identifiers are still required for duplicate detection or loop prevention.

### Our proposed architectural decision

- **Pattern:** Transactional Outbox.
- **Storage:** Existing PostgreSQL database.
- **Audit history:** Separate, append-only history table.
- **Delivery tracking:** Dedicated outbox table.
- **Processing:** Background logic within the existing Node.js application.
- **Additional infrastructure:** None at this stage.

The next problem I would discuss is **how our Node.js backend knows that a new event has been inserted into the outbox table**.

We have three interesting options using our existing components:

1. Periodic polling.
2. PostgreSQL `LISTEN/NOTIFY`.
3. A combination of polling and notifications.

We should evaluate these against our 30-second synchronization requirement, database load, reliability and implementation complexity before making a decision.

---

## Turn 22

### User

before we discuss this three options 
if you want to update the design file or desicion file you can do that so if you want we can do later
after that we can discuss on this 3 options 


### Assistant · progress

I’ll record the separate outbox decision and update the existing architecture diagram. Then I’ll compare polling, `LISTEN/NOTIFY`, and the combination against our latency and restart requirements.

### Assistant · progress

The diagram now shows background sync inside the existing Node.js backend. I also checked PostgreSQL’s notification behavior. A disconnected listener can miss a signal, and a delayed retry can become due without any new database write. Both cases matter for choosing how the backend finds work.

### Assistant

I updated both documents to reflect our first architectural improvement.

- [03-system-design.md](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md) — Updated the existing high-level architecture diagram with the transactional outbox and background processing.
- [06-design-decisions.md](H:/Learnings/tequity-two-way-sync/docs/06-design-decisions.md) — Recorded our decision, rejected alternatives, trade-offs and remaining challenges.

Now let's discuss how our backend discovers pending outbox events.

## 1. Option A — Periodic polling

This is the simplest approach and something I would consider first.

Our Node.js backend periodically queries PostgreSQL to check whether any events are ready for processing.

```mermaid
sequenceDiagram
    participant B as Node.js Backend
    participant DB as PostgreSQL
    participant SF as Salesforce

    loop Every 1 second
        B->>DB: Fetch pending events
        DB-->>B: No events
    end

    Note over DB: New outbox event inserted

    B->>DB: Fetch pending events
    DB-->>B: Return pending events
    B->>SF: Update record
    SF-->>B: Success
    B->>DB: Mark event completed
```

Conceptually, our query would look like this:

```sql
SELECT *
FROM sync_outbox
WHERE status = 'PENDING'
  AND next_retry_at <= NOW()
ORDER BY created_at
LIMIT 50;
```

This illustrates event discovery. Safe coordination between concurrent processors is a separate concern.

### Advantages

- Simple to implement and debug.
- Automatically discovers pending events after restarts.
- Naturally supports scheduled retries.
- No additional infrastructure.
- No persistent notification connection required.

### Disadvantages

- Queries execute even when there is no work.
- Adds some synchronization latency.
- Multiple backend instances can compete for the same events.
- Inefficient queries can increase database load.

### How expensive would polling be for us?

Let's calculate using different polling intervals, assuming one backend instance and one scheduled query per interval.

| Polling interval | Queries/second | Queries/day | Maximum nominal discovery delay |
|---|---:|---:|---:|
| 100 ms | 10 | 864,000 | 100 ms |
| 500 ms | 2 | 172,800 | 500 ms |
| 1 second | 1 | 86,400 | 1 second |
| 2 seconds | 0.5 | 43,200 | 2 seconds |
| 5 seconds | 0.2 | 17,280 | 5 seconds |

These figures exclude additional queries while draining a backlog.

Our requirement is synchronization within **30 seconds**. A one-second polling interval consumes approximately 3.3% of that latency budget under normal scheduling conditions.

Also, remember that our production volume of five million records belongs to customers and contacts. We are querying a separate, appropriately indexed outbox table.

One indexed discovery query per second is a reasonable starting assumption for PostgreSQL, subject to measurement.

---

## 2. Option B — PostgreSQL LISTEN/NOTIFY

PostgreSQL provides a built-in notification mechanism that allows connected applications to receive signals when something happens.

It works through two commands:

- `LISTEN` — Subscribe to a notification channel.
- `NOTIFY` — Send a notification to listeners on that channel.

Our Node.js backend maintains a listening database connection.

```mermaid
sequenceDiagram
    participant API as Node.js API
    participant DB as PostgreSQL
    participant Sync as Background Sync
    participant SF as Salesforce

    Sync->>DB: LISTEN outbox_events

    API->>DB: BEGIN
    API->>DB: Update contact
    API->>DB: Insert outbox event
    API->>DB: NOTIFY outbox_events
    API->>DB: COMMIT

    DB-->>Sync: New work available
    Sync->>DB: Fetch pending events
    DB-->>Sync: Return events
    Sync->>SF: Update record
    SF-->>Sync: Success
    Sync->>DB: Mark completed
```

Both the API and background sync still run inside the same Node.js application.

The listening connection subscribes using:

```sql
LISTEN outbox_events;
```

When inserting an outbox event, we can execute:

```sql
NOTIFY outbox_events;
```

PostgreSQL delivers the notification after the transaction commits successfully. [PostgreSQL NOTIFY documentation](https://www.postgresql.org/docs/current/sql-notify.html)

### Advantages

- Near-immediate event discovery under healthy conditions.
- Fewer unnecessary queries during idle periods.
- Uses an existing PostgreSQL capability.
- No external messaging infrastructure.

### Disadvantages

- Requires a persistent listening connection.
- Requires reconnection and subscription management.
- Notifications can be missed while disconnected.
- Multiple listeners receive the same notification.
- Scheduled retries require additional handling.

### Problem 1 — Missed notifications

Consider this scenario:

```mermaid
sequenceDiagram
    participant API as Backend API
    participant DB as PostgreSQL
    participant Sync as Background Sync

    Note over Sync: Listener disconnected
    API->>DB: Insert outbox event
    API->>DB: NOTIFY
    DB--xSync: Notification missed
    Note over Sync: Listener reconnects
    Sync->>DB: LISTEN again
    Note over DB: Event still pending
```

Our outbox event is safely stored. However, PostgreSQL does not replay notifications sent while the listener was disconnected.

We would need to check existing pending events after subscribing or reconnecting. [PostgreSQL LISTEN documentation](https://www.postgresql.org/docs/current/sql-listen.html)

### Problem 2 — Scheduled retries

This is particularly relevant to our assessment.

Suppose:

- At 10:00:00, an event is inserted.
- At 10:00:01, Salesforce rejects the request temporarily.
- We schedule the next retry for 10:00:11.
- No other edits occur.

At 10:00:11, who wakes up our background processing?

Time passing does not automatically generate a PostgreSQL notification.

We would need a timer, scheduled check or another mechanism to discover that the retry is due.

---

## 3. Option C — Hybrid approach

We combine PostgreSQL notifications with periodic polling.

- `LISTEN/NOTIFY` provides fast discovery.
- Periodic polling discovers missed notifications and scheduled retries.
- PostgreSQL outbox remains the durable record of pending work.

```mermaid
flowchart TD
    API[Node.js API] -->|Insert event| DB[(PostgreSQL Outbox)]

    DB -->|LISTEN / NOTIFY| Sync[Background Sync]

    Timer[Periodic timer] -->|Every 5 seconds| Sync

    Sync -->|Fetch pending events| DB
    Sync -->|REST API| SF[Salesforce]
    SF -->|Response| Sync
    Sync -->|Update delivery status| DB
```

The timer and notification listener are both part of our existing backend.

### Advantages

- Near-immediate event discovery.
- Recovery from missed notifications.
- Support for scheduled retries.
- Fewer idle polling queries than frequent polling.
- No external infrastructure.

### Disadvantages

- More implementation complexity.
- Two mechanisms can trigger processing simultaneously.
- Requires listener connection management.
- More scenarios to test and monitor.
- Still requires periodic polling.

---

## 4. Comparing all three approaches

| Criteria | Polling | LISTEN/NOTIFY alone | Hybrid |
|---|---|---|---|
| Implementation complexity | Low | Medium | Medium–High |
| Event discovery | Interval-based | Near immediate | Near immediate |
| Idle database queries | Regular | Minimal | Infrequent |
| Restart recovery | Straightforward | Requires startup check | Straightforward |
| Missed notification recovery | Automatic | Requires additional handling | Automatic |
| Scheduled retries | Straightforward | Requires additional handling | Straightforward |
| Persistent listener connection | No | Yes | Yes |
| Additional infrastructure | None | None | None |
| Operational complexity | Low | Medium | Higher |

## 5. What would I choose for our system?

I would start with **periodic polling at a one-second interval**, with indexed, batched reads and continuous processing while a backlog exists.

Let's evaluate this against our current assumptions.

| Parameter | Our assumption or requirement |
|---|---:|
| Total peak edits | 40/second |
| Outbound peak edits | 20/second |
| Salesforce API limit | 100 requests/second |
| Maximum synchronization latency | 30 seconds |
| Proposed polling interval | 1 second |
| Initial fetch batch size | 50 events |

One scheduled fetch can discover up to 50 pending events against an assumed arrival rate of 20 outbound edits per second. Actual delivery capacity will also depend on Salesforce response times, concurrency, retries and rate limiting.

The hybrid approach is attractive, but I would introduce it only if we establish that polling latency or database overhead is becoming a measurable problem.

**There is another important question before we finalize polling.**

Suppose our backend polls every second, fetches 20 events, and each Salesforce API call takes 200 milliseconds.

If we process them sequentially:

```text
20 events × 200 ms = 4 seconds
```

Every second, another 20 events arrive, but we can process only five events per second.

Our backlog keeps growing even though Salesforce is healthy and we are comfortably below its rate limit.

This brings us to the next design challenge: **how should we process multiple pending events concurrently while preserving ordering, preventing duplicate processing and respecting the 100-request-per-second limit?**

I would settle the polling approach first and then discuss this concurrency problem independently.

---

## Turn 23

### User

Okay lets go with polling every 1 second for now. Update the design and decision files with the reasoning and trade-offs. After that lets discuss how we can handle concurrency while maintaining ordering and rate limits.


### Assistant · progress

I’ll record one-second polling in the design and decision files, including how it behaves during a backlog. Then I’ll walk through concurrency with two edits to the same contact and one to a different contact.

### Assistant

Updated both documents with our polling decision.

- [03-system-design.md](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md:69) — One-second polling while idle, immediate discovery on startup, and continuous processing when a backlog exists.
- [06-design-decisions.md](H:/Learnings/tequity-two-way-sync/docs/06-design-decisions.md:33) — Reasoning, trade-offs, rejected alternatives and conditions under which we should reconsider polling.

Now let's discuss our next challenge.

## 1. Understanding the concurrency problem

Currently, our backend polls PostgreSQL and fetches pending events.

Assume we have the following workload:

| Parameter | Value |
|---|---:|
| Peak outbound edits | 20/sec |
| Salesforce API limit | 100 requests/sec |
| Average API response time (assumed) | 200 ms |
| Polling interval | 1 second |

If we process requests sequentially:

```text
Processing capacity = 1,000 ms / 200 ms
                    = 5 requests/sec

Incoming events     = 20/sec
Backlog growth      = 15 events/sec
                    = 900 events/minute
```

Eventually, we violate our 30-second synchronization requirement.

We need concurrent processing. However, concurrency introduces three separate problems.

- How many requests can we execute simultaneously?
- How do we maintain the correct ordering of updates?
- How do we ensure we never exceed Salesforce's rate limit?

## 2. Approach A — Process everything in parallel

Suppose our polling query returns these five events.

| Event | Contact ID | Change | Time |
|---|---|---|---|
| E1 | 101 | City → Delhi | 10:00:01 |
| E2 | 102 | Phone → 222 | 10:00:02 |
| E3 | 101 | City → Mumbai | 10:00:03 |
| E4 | 103 | City → Jaipur | 10:00:04 |
| E5 | 101 | City → Pune | 10:00:05 |

In Node.js, we could simply execute:

```typescript
await Promise.all(
  events.map(event => sendToSalesforce(event))
);
```

This improves throughput, but imagine Salesforce processes the requests in the following order:

```mermaid
sequenceDiagram
    participant B as Backend
    participant SF as Salesforce

    par Concurrent requests
        B->>SF: E1 - City Delhi
        B->>SF: E3 - City Mumbai
        B->>SF: E5 - City Pune
    end

    Note over SF: E3 applied first - Mumbai
    Note over SF: E5 applied second - Pune
    Note over SF: E1 applied last - Delhi
```

The expected final city is **Pune**, but Salesforce ends up storing **Delhi**.

Unrestricted concurrency introduces:

- Out-of-order updates.
- Potential API rate-limit violations.
- Resource exhaustion during large backlogs.
- Difficult retry coordination.

**Verdict:** Too risky for our consistency requirements.

## 3. Approach B — Limited concurrency

Instead of sending everything simultaneously, we allow only a fixed number of requests to be in progress.

For example, let's allow 10 concurrent requests.

```mermaid
flowchart LR
    O[(PostgreSQL Outbox)] --> P[Polling]
    P --> C[Concurrency Controller]

    C --> R1[Request 1]
    C --> R2[Request 2]
    C --> R3[Request 3]
    C --> R4[...]
    C --> R5[Request 10]

    R1 --> SF[Salesforce]
    R2 --> SF
    R3 --> SF
    R4 --> SF
    R5 --> SF
```

These are asynchronous operations within our existing Node.js application. We don't need ten separate servers or threads.

Let's calculate the theoretical throughput at different concurrency levels.

| Concurrent requests | Average API latency | Theoretical throughput |
|---:|---:|---:|
| 1 | 200 ms | 5/sec |
| 5 | 200 ms | 25/sec |
| 10 | 200 ms | 50/sec |
| 15 | 200 ms | 75/sec |
| 20 | 200 ms | 100/sec |

The formula is:

```text
Throughput ≈ Concurrency / Average response time in seconds
```

With 10 concurrent requests, we could theoretically handle 50 requests per second at our assumed latency.

However, two problems remain.

**Problem A — Ordering**

Two concurrent requests can still update the same contact in the wrong order.

**Problem B — Rate limiting**

Suppose Salesforce starts responding faster.

```text
Concurrency = 10
API latency = 50 ms

Throughput = 10 / 0.05
           = 200 requests/sec
```

We could exceed Salesforce's limit despite allowing only ten concurrent requests.

This is an important distinction:

| Concurrency limiting | Rate limiting |
|---|---|
| Controls how many requests are currently in progress. | Controls how many requests can start during a period. |
| Protects application resources. | Protects the Salesforce API quota. |
| Measured in active requests. | Measured in requests per second. |

We need both controls.

## 4. Approach C — Parallel processing across records, sequential processing within a record

Let's come back to our five events.

Do we actually need to process Contact 101 before Contact 102?

No. They are independent records.

However, the three updates belonging to Contact 101 need to respect their established order.

We can group events using their object type and record ID.

```mermaid
flowchart LR
    O[(Outbox)] --> P[Polling]
    P --> G[Group by record]

    G --> A1["Contact 101<br/>E1: Delhi"]
    A1 --> A2["E3: Mumbai"]
    A2 --> A3["E5: Pune"]

    G --> B1["Contact 102<br/>E2: Phone 222"]

    G --> C1["Contact 103<br/>E4: Jaipur"]

    A3 --> SF[Salesforce]
    B1 --> SF
    C1 --> SF
```

Conceptually, processing would look like this:

| Time slot | Contact 101 | Contact 102 | Contact 103 |
|---|---|---|---|
| T1 | E1 | E2 | E4 |
| T2 | E3 | Completed | Completed |
| T3 | E5 | Completed | Completed |

Each record has at most one outbound request in progress at a time. Different records can progress concurrently.

### Advantages

- Preserves outbound ordering for each record.
- Enables parallel processing across independent records.
- A slow request for one contact does not block every other contact.
- Can be implemented within our existing backend.

### Disadvantages

- We need to track records currently being processed.
- Ordering must be maintained across polling batches and retries.
- A frequently edited record can become a bottleneck.
- Multiple backend instances would require shared coordination.
- A contact creation may depend on its customer being synchronized first.

There is also a subtle issue with retries.

Suppose E1 fails, but E3 and E5 succeed. If we later retry E1, we could overwrite Pune with Delhi.

We need to decide whether to block subsequent edits for that record, skip superseded work, or use another ordering rule.

We'll need to address that explicitly.

## 5. How do we handle rate limiting?

Even with record-level ordering and controlled concurrency, we need an independent mechanism to enforce the API limit.

We have several options.

| Algorithm | How it works | Trade-off |
|---|---|---|
| Fixed Window | Allows up to a configured number of requests in each fixed second. | Simple, but can produce bursts around window boundaries. |
| Sliding Window | Counts requests made during the preceding 1,000 milliseconds. | More precise, with additional tracking. |
| Token Bucket | Generates tokens at a configured rate and consumes one per request. | Supports controlled bursts, but may exceed a strict rolling-second cap. |
| Leaky Bucket / paced sending | Spaces outgoing requests at a controlled interval. | Predictable traffic, but less flexibility for bursts. |

Given our problem statement explicitly says **at most 100 requests per second**, I would initially consider a sliding window or paced sending.

We can provisionally target 80 requests per second, leaving 20% headroom. Every attempt, including retries, must pass through the same rate limiter.

## 6. Our potential next architecture

This is for discussion. I haven't added these proposals to our design documents yet.

```mermaid
flowchart LR
    DB[(PostgreSQL Outbox)]

    subgraph Node["Existing Node.js Backend"]
        P[Polling every 1 second]
        O[Record Ordering]
        C[Concurrency Limit]
        R[Rate Limiter]

        P --> O
        O --> C
        C --> R
    end

    DB --> P
    R --> SF[Salesforce]
    SF -->|Result| Node
```

All of these can initially be implemented as application logic inside our existing Node.js backend.

We still have no immediate requirement for Redis, Kafka, RabbitMQ or a separately deployed worker.

## 7. My recommendation for discussion

| Design parameter | Proposed starting value |
|---|---|
| Polling interval | 1 second — agreed |
| Fetch batch size | 50 |
| Maximum concurrent Salesforce calls | 10 |
| Ordering | Sequential per record |
| Parallelism | Across independent records |
| Rate limiting | Sliding window |
| Operational rate limit | 80 requests/sec |
| Maximum permitted limit | 100 requests/sec |

These are provisional values. For example, ten concurrent calls at 200 ms average latency provide approximately 50 requests/sec, so the 80 requests/sec rate limiter would only become active if responses were faster or concurrency increased.

---

**Before we finalize this, I want to challenge our own proposed design with one more question.**

Suppose a finance user changes the same contact's city three times within one second, before our poller processes anything.

```text
10:00:01.100 → Delhi
10:00:01.300 → Mumbai
10:00:01.500 → Pune
```

Do we really need to send three separate API requests to Salesforce?

Could we preserve all three edits in our history table, but send only the final city, Pune, to Salesforce?

This technique is called **event coalescing**. It could reduce API consumption and considerably simplify some ordering scenarios, particularly during our six-hour outage recovery.

However, we need to establish whether the business requires every intermediate value to reach Salesforce or whether preserving those values in our audit history is sufficient.

I think this is worth discussing before we settle on our concurrency strategy.

---

## Turn 24

### User

I think we can send only the latest value to Salesforce as we are already maintaining all the changes in history table. But what problems can this approach introduce? Lets discuss event coalescing before finalizing this.


### Assistant

I agree that **event coalescing is worth considering for our system**, particularly because we already maintain a separate edit history table.

However, we need to distinguish between preserving every business change and delivering every intermediate value to Salesforce. Our interpretation of that requirement will determine whether coalescing is acceptable.

Let's explore it properly.

## 1. What is event coalescing?

Event coalescing means combining multiple pending changes into fewer operations while preserving the intended final state.

Suppose a finance user updates the same contact multiple times before our poller runs.

| Event | Time | Field | Value |
|---|---|---|---|
| E1 | 10:00:01.100 | City | Delhi |
| E2 | 10:00:01.300 | City | Mumbai |
| E3 | 10:00:01.500 | City | Pune |

Without coalescing, we make three Salesforce API calls.

With coalescing, we make one.

```mermaid
flowchart LR
    E1["E1: Delhi"] --> H[(Edit History)]
    E2["E2: Mumbai"] --> H
    E3["E3: Pune"] --> H

    E1 --> C[Coalescing]
    E2 --> C
    E3 --> C

    C -->|City: Pune| SF[Salesforce]
```

Our history contains all three edits, including their actors and timestamps. Salesforce receives the final value.

## 2. What benefits do we get?

- Fewer Salesforce API calls.
- Faster backlog recovery after outages.
- Reduced network traffic.
- Less unnecessary processing in Salesforce.
- Fewer obsolete updates and retries.
- Reduced pressure on our rate limiter.

This becomes particularly useful during the six-hour outage.

Based on our assumed workload:

```text
Outbound edits per second = 20
Outage duration           = 6 hours
                          = 21,600 seconds

Total pending edits       = 20 × 21,600
                          = 432,000
```

Depending on how frequently users edit the same records, we could reduce the pending requests considerably.

| Hypothetical reduction | Remaining API requests |
|---|---:|
| 0% | 432,000 |
| 25% | 324,000 |
| 50% | 216,000 |
| 75% | 108,000 |

These are illustrative scenarios. We should calculate our eventual recovery capacity assuming **zero coalescing benefit**, since all edits could affect different records.

## 3. What problems can event coalescing introduce?

### Problem 1 — Losing independent field changes

Suppose we have these pending events for Contact 101.

| Event | Changed field | Value |
|---|---|---|
| E1 | City | Noida |
| E2 | Phone | 9876543210 |
| E3 | Email | rahul@example.com |
| E4 | City | Pune |

If we simply select the latest event for this record, we send:

```json
{
  "city": "Pune"
}
```

We have lost the phone and email changes.

Instead, we need to calculate the latest eligible value **for each changed field**.

```json
{
  "city": "Pune",
  "phone": "9876543210",
  "email": "rahul@example.com"
}
```

This is called **field-level coalescing**.

It aligns well with our existing decision to send only changed fields.

### Problem 2 — A newer Salesforce edit already exists

This is one of the most important challenges in our two-way sync.

Consider this timeline:

| Time | Source | Action |
|---|---|---|
| 10:00:01 | Portal | City → Delhi |
| 10:00:02 | Portal | City → Mumbai |
| 10:00:03 | Portal | City → Pune |
| 10:00:04 | Salesforce | City → Bangalore |
| 10:00:05 | Portal | Receives Bangalore webhook |
| 10:00:06 | Poller | Processes pending portal events |

Our outbox contains Delhi, Mumbai and Pune.

According to our provisional conflict resolution rule, Bangalore is the current winning value.

If the poller blindly coalesces its pending events, it sends Pune to Salesforce and overwrites Bangalore.

**Possible handling:** Before sending, verify whether each pending field change is still the current winner according to our conflict resolution rules.

This also exposes a dependency.

```mermaid
flowchart LR
    A[Field-level ordering] --> B[Conflict resolution]
    B --> C[Event coalescing]
    C --> D[Outbound delivery]
```

We must understand conflict resolution before we can safely finalize coalescing.

There is still a race if Salesforce changes again between our verification and the API call. We will need to examine that separately.

### Problem 3 — An older request is already in progress

Consider this scenario.

```mermaid
sequenceDiagram
    participant P as Portal
    participant B as Background Sync
    participant SF as Salesforce

    P->>B: E1 - Delhi
    B->>SF: Update Delhi

    Note over B,SF: Request is still processing

    P->>B: E2 - Mumbai
    P->>B: E3 - Pune

    B->>SF: Update Pune
    Note over SF: Pune applied first
    Note over SF: Delhi applied afterwards
```

Even though we coalesced the pending changes correctly, the final Salesforce value could become Delhi.

Coalescing cannot cancel a request that Salesforce is already processing.

**Possible handling:** Allow only one active outbound request per record. Coalesce subsequent pending changes while waiting for that request to finish.

We must also handle timeouts where we don't know whether the original request succeeded.

### Problem 4 — Creates and updates have different behavior

Suppose the portal creates a new contact and immediately edits it.

| Event | Operation | Change |
|---|---|---|
| E1 | CREATE | Name → Rahul |
| E2 | UPDATE | City → Noida |
| E3 | UPDATE | Phone → 9999999999 |

If we discard the create event and retain only the latest updates, Salesforce has no corresponding contact to update.

However, if the create request has never been sent, we could potentially combine all three events into a single create request.

```json
{
  "name": "Rahul",
  "city": "Noida",
  "phone": "9999999999"
}
```

This gets more complicated when:

- The create request is already in progress.
- Salesforce created the record but our backend lost the response.
- The associated customer has not been created in Salesforce yet.

**My initial preference:** Start with coalescing only pending updates to existing, matched records. Handle create operations separately until we establish their identity and retry rules.

### Problem 5 — Salesforce business processes may depend on intermediate changes

This is a business-level concern that we should discuss with the client.

Consider a customer's status.

| Event | Status |
|---|---|
| E1 | Pending |
| E2 | Approved |
| E3 | Suspended |

Suppose Salesforce has business automation that triggers when a customer becomes approved, such as sending a notification or starting an onboarding process.

If we send only `Suspended`, Salesforce never observes the `Approved` transition.

Our local history is complete, but the Salesforce business process may never execute.

The problem statement doesn't tell us whether such automation exists.

We should add an important client question when we update our assumptions document:

> Does Salesforce need to receive every intermediate field change for business workflows, reporting or automation, or is synchronizing the final value sufficient when complete edit history is preserved in the portal?

We might eventually allow coalescing for some fields while processing others individually.

### Problem 6 — Losing track of coalesced events

Suppose we have these three outbox entries.

| Event | Value | Status |
|---|---|---|
| E1 | Delhi | PENDING |
| E2 | Mumbai | PENDING |
| E3 | Pune | PENDING |

After coalescing, what happens to E1 and E2?

Deleting them immediately could make troubleshooting difficult. Marking them as successfully delivered would also be inaccurate.

We could introduce a concept called `SUPERSEDED`.

| Event | Value | Status |
|---|---|---|
| E1 | Delhi | SUPERSEDED |
| E2 | Mumbai | SUPERSEDED |
| E3 | Pune | COMPLETED |

This tells us which values reached Salesforce and which became unnecessary because newer values replaced them.

However, an event containing multiple changed fields can be **partially superseded**.

For example:

```text
E1: { city: Delhi, phone: 111 }
E2: { city: Pune }
```

E1's city is superseded, but its phone still needs delivery.

This introduces additional complexity into our outbox tracking and data model.

### Problem 7 — Coalescing could increase synchronization latency

Suppose we decide to wait five seconds after every edit to collect more changes.

```text
10:00:00 → Edit received → Wait 5 seconds
10:00:04 → New edit      → Restart timer
10:00:08 → New edit      → Restart timer
10:00:12 → New edit      → Restart timer
```

If someone continuously edits a record, synchronization could be delayed indefinitely.

That would violate our 30-second requirement.

Fortunately, we already have our one-second polling interval.

We can coalesce edits that are already pending when processing begins, without introducing an additional waiting period.

## 4. Different ways to implement coalescing

We have three reasonable approaches.

| Aspect | Write-time coalescing | Read-time coalescing | Separate pending state table |
|---|---|---|---|
| How it works | Merge changes into an existing pending row during portal save | Store individual events and combine eligible changes during processing | Maintain a separate representation of the latest pending changes |
| Portal write complexity | Higher | Lower | Higher |
| Outbox storage | Lower | Higher | Additional storage |
| Concurrent edit handling | More complicated | Requires careful event claiming | More complicated |
| Troubleshooting | Moderate | Easier | Moderate |
| Audit history | Preserved separately | Preserved separately | Preserved separately |
| Additional table required | No | No | Yes |

I would initially favor **read-time coalescing** because it keeps our portal save transaction simple and preserves individual outbox events until we decide what needs delivery.

We can start with our existing outbox design and introduce the optimization during processing.

## 5. Do we actually need coalescing right now?

This is where I would challenge our initial thinking slightly.

Our assumed peak workload is:

```text
Peak outbound edits = 20/sec
Salesforce limit    = 100 requests/sec
```

Under our current assumptions, normal traffic consumes approximately 20% of the Salesforce request limit before retries and other API calls.

We have considerable theoretical headroom.

| Scenario | Benefit of coalescing |
|---|---|
| Normal operation with unrelated records | Low |
| Multiple rapid edits to the same record | High |
| Six-hour outage with repeated record edits | Potentially high |
| Six-hour outage with entirely distinct records | Low |
| Frequently edited customer records | High |

Coalescing introduces correctness challenges that we would have to solve even when its performance benefit is small.

## 6. My recommendation

I would keep event coalescing as an **optional optimization** at this stage, subject to the following rules if we adopt it:

- Preserve every accepted edit in the history table.
- Coalesce only eligible pending updates.
- Determine the winning value independently for each field.
- Respect conflict resolution decisions.
- Keep create operations and uncertain in-flight requests separate.
- Avoid adding any extra waiting period.
- Confirm whether Salesforce needs intermediate changes.
- Calculate baseline recovery capacity without depending on coalescing.

**I would solve record-level ordering and concurrency first.** These are required whether we implement coalescing or not.

Once those rules are clear, we can evaluate whether coalescing during normal operation, outage recovery, or both is worth the additional complexity.

One thing I'd like your opinion on before we proceed: **Should we prioritize a simpler implementation that sends every eligible edit in order initially, and introduce coalescing later only if the recovery calculations or performance requirements justify it?**

---

## Turn 25

### User

Okay lets keep event coalescing as a future optimization for now and send every eligible edit in order. Add this in design decisions file with reasoning and lets discuss how we can handle record level ordering and concurrency.


### Assistant · progress

I’ll record why we’re deferring coalescing, then walk through how two edits to one contact can stay in order while another contact syncs in parallel.

### Assistant

Updated [Decision 05 — Defer event coalescing](H:/Learnings/tequity-two-way-sync/docs/06-design-decisions.md:46) with our reasoning, trade-offs and conditions for reconsidering it in the future.

Now let's solve **record-level ordering and concurrency** using our existing Node.js backend and PostgreSQL.

## 1. What exactly are we trying to achieve?

Suppose our outbox contains the following events.

| Event | Record | Change | Status |
|---|---|---|---|
| E1 | Contact 101 | City → Delhi | PENDING |
| E2 | Contact 102 | Phone → 222 | PENDING |
| E3 | Contact 101 | City → Mumbai | PENDING |
| E4 | Contact 103 | Email → abc@example.com | PENDING |
| E5 | Contact 101 | City → Pune | PENDING |
| E6 | Contact 102 | Phone → 333 | PENDING |

Our desired execution looks like this:

```mermaid
flowchart LR
    subgraph A["Contact 101"]
        E1["E1: Delhi"] --> E3["E3: Mumbai"] --> E5["E5: Pune"]
    end

    subgraph B["Contact 102"]
        E2["E2: 222"] --> E6["E6: 333"]
    end

    subgraph C["Contact 103"]
        E4["E4: Email update"]
    end
```

All three groups can execute concurrently.

| Execution round | Contact 101 | Contact 102 | Contact 103 |
|---|---|---|---|
| 1 | E1 | E2 | E4 |
| 2 | E3 | E6 | Completed |
| 3 | E5 | Completed | Completed |

The rounds are illustrative. Contact 102 can immediately process E6 once E2 succeeds, even if E1 is still running.

Our fundamental rule is **one active outbound request per record, with multiple independent records processed concurrently**.

## 2. Approach A — In-memory grouping using Node.js

This is probably the simplest implementation.

When our poller fetches pending events, we group them using their object type and record ID.

```typescript
const groups = new Map<string, SyncEvent[]>();

for (const event of events) {
  const key = `${event.objectType}:${event.recordId}`;

  if (!groups.has(key)) {
    groups.set(key, []);
  }

  groups.get(key)!.push(event);
}
```

Assuming events arrive in the correct sequence, we get:

```text
Contact:101 → [E1, E3, E5]
Contact:102 → [E2, E6]
Contact:103 → [E4]
```

We can process these groups concurrently and process events within each group sequentially.

### Advantages

- Easy to understand and implement.
- No additional infrastructure.
- Minimal database coordination.
- Suitable for experimenting with a single backend instance.

### Problems

**What happens when the next polling cycle starts?**

Suppose E1 is still being processed and another polling cycle fetches E3. We need a shared in-memory registry of active records across polling cycles.

**What happens when we introduce another backend instance?**

```mermaid
flowchart TD
    DB[(PostgreSQL Outbox)]

    DB --> B1[Backend Instance 1]
    DB --> B2[Backend Instance 2]

    B1 -->|E1: Delhi| SF[Salesforce]
    B2 -->|E3: Mumbai| SF
```

Both instances have separate memory. Neither knows which record the other is processing.

**What happens when an event fails?**

Later events must respect the unresolved earlier event across retries and restarts.

**Verdict:** Reasonable for a single process, but we would need additional coordination as we scale.

## 3. Approach B — PostgreSQL row locking

PostgreSQL provides a useful mechanism called `FOR UPDATE SKIP LOCKED`.

Conceptually:

```sql
SELECT *
FROM sync_outbox
WHERE status = 'PENDING'
ORDER BY created_at
LIMIT 10
FOR UPDATE SKIP LOCKED;
```

When one processor locks a row, another processor can skip that locked row and select other available rows.

This helps prevent multiple processors from claiming the same event simultaneously.

However, there is an important problem.

Suppose:

| Event | Record | Processor |
|---|---|---|
| E1 | Contact 101 | Processor A |
| E2 | Contact 102 | Processor A |
| E3 | Contact 101 | Processor B |

Processor B successfully skips the locked E1 but picks E3.

Both processors are now working on Contact 101.

**Row-level locking alone protects individual events. We also need ordering across events belonging to the same record.**

Additionally, we should avoid holding a database transaction open while waiting for Salesforce. We would need to claim work in a short transaction and record its processing status.

## 4. Approach C — Allow only the earliest unresolved event per record

This is the approach I would recommend exploring for our system.

We introduce a sequence number for outbound edits belonging to each record.

Our outbox could conceptually look like this:

| Event | Record ID | Sequence | Status | Eligible now? |
|---|---|---:|---|---|
| E1 | 101 | 1 | PENDING | Yes |
| E2 | 102 | 1 | PENDING | Yes |
| E3 | 101 | 2 | PENDING | No |
| E4 | 103 | 1 | PENDING | Yes |
| E5 | 101 | 3 | PENDING | No |
| E6 | 102 | 2 | PENDING | No |

The sequence number is allocated atomically when accepting a portal edit, alongside its outbox entry.

The poller selects an event only when:

- It is pending and ready for processing.
- No earlier unresolved event exists for the same record.
- Its required dependencies, such as customer creation, have been satisfied.

The query would conceptually look like this:

```sql
SELECT *
FROM sync_outbox AS current_event
WHERE current_event.status = 'PENDING'
  AND current_event.next_retry_at <= NOW()
  AND NOT EXISTS (
      SELECT 1
      FROM sync_outbox AS earlier
      WHERE earlier.object_type = current_event.object_type
        AND earlier.record_id = current_event.record_id
        AND earlier.sequence_no < current_event.sequence_no
        AND earlier.status IN (
            'PENDING',
            'PROCESSING',
            'BLOCKED'
        )
  )
ORDER BY current_event.created_at
LIMIT 10
FOR UPDATE SKIP LOCKED;
```

We would claim selected rows by marking them `PROCESSING` within the same short database transaction.

The Salesforce API call happens after that transaction commits.

### How would this work?

```mermaid
sequenceDiagram
    participant B as Node.js Backend
    participant DB as PostgreSQL
    participant SF as Salesforce

    B->>DB: Claim earliest eligible events
    DB-->>B: E1, E2, E4

    par Contact 101
        B->>SF: E1 - Delhi
        SF-->>B: Success
        B->>DB: Mark E1 completed
    and Contact 102
        B->>SF: E2 - Phone 222
        SF-->>B: Success
        B->>DB: Mark E2 completed
    and Contact 103
        B->>SF: E4 - Email update
        SF-->>B: Success
        B->>DB: Mark E4 completed
    end

    B->>DB: Claim next eligible events
    DB-->>B: E3, E6
```

The database now coordinates which events are eligible for processing.

### Advantages

- Preserves outbound record-level ordering across polling batches.
- Supports multiple backend instances claiming independent records.
- Keeps ordering information durable across restarts.
- Allows independent records to continue processing during failures.
- Uses our existing PostgreSQL infrastructure.

### Disadvantages

- More complex database queries and indexing.
- Requires atomic sequence number allocation.
- Failed events can block subsequent events for the same record.
- We need recovery logic for events stuck in `PROCESSING`.
- Frequently updated records can become bottlenecks.

## 5. What happens when an earlier event fails?

This is where ordering becomes interesting.

Suppose Salesforce temporarily rejects E1.

| Event | Record | Change | Status |
|---|---|---|---|
| E1 | 101 | Delhi | Waiting for retry |
| E3 | 101 | Mumbai | Blocked by E1 |
| E5 | 101 | Pune | Blocked by E1 |
| E2 | 102 | Phone 222 | Completed |
| E4 | 103 | Email | Completed |

We have two possible approaches.

| Approach | Advantage | Disadvantage |
|---|---|---|
| Block subsequent events for Contact 101 | Preserves strict ordering | Later edits experience additional delay |
| Allow subsequent events to proceed | Improves availability | Retrying E1 can overwrite a newer value |

Since we have agreed to send every eligible edit in order, I would initially block subsequent events for that record until the earlier event succeeds or receives an explicit resolution.

This is known as **head-of-line blocking**.

It introduces a trade-off with our 30-second requirement. In particular, a permanently rejected edit cannot be allowed to block the record indefinitely without escalation and a resolution policy.

## 6. How much concurrency should we allow?

Let's start with our previous proposed values.

| Parameter | Proposed value |
|---|---:|
| Peak outbound traffic | 20 edits/sec |
| Average Salesforce latency | 200 ms, assumed |
| Maximum concurrent requests | 10 |
| Operational rate limit | 80 requests/sec |
| Salesforce hard limit | 100 requests/sec |

Our theoretical processing capacity is:

```text
10 concurrent requests / 0.2 seconds
= 50 requests/sec
```

Actual throughput depends on API latency, record distribution, retries and available processing capacity.

We could implement a concurrency controller inside Node.js that allows a maximum of ten active Salesforce requests.

Whenever one finishes, another eligible event takes its place.

We would also need a separate rate limiter to control request starts, including retries.

## 7. How the components could work together

This is a proposal for discussion. I haven't added it to our design document yet.

```mermaid
flowchart TD
    DB[(PostgreSQL Outbox)]

    subgraph Backend["Node.js Backend"]
        P[Poll for work]
        C[Claim earliest eligible events]
        L[Concurrency limit: 10]
        R[Shared rate-limit check]
        A[Salesforce API client]

        P --> C
        C --> L
        L --> R
        R --> A
    end

    C <-->|Claim and update status| DB
    A -->|REST API| SF[Salesforce]
    SF -->|Response| A
    A -->|Save delivery outcome| DB
```

We should only claim work when capacity is available and avoid overlapping claims for the same record.

An in-memory rate limiter can initially work with a single sending instance. If we introduce multiple sending instances, we will need to coordinate the global Salesforce quota across them.

## 8. My recommendation

| Decision | Recommendation |
|---|---|
| Ordering granularity | Per record |
| Ordering mechanism | Atomically allocated record sequence number |
| Concurrency across records | Allowed |
| Concurrency within a record | One active outbound request |
| Event claiming | PostgreSQL eligibility check and `SKIP LOCKED` |
| Initial concurrency | 10, subject to validation |
| Failed event | Block subsequent events for that record pending resolution |
| Rate limiting | Separate control shared across all outbound requests |
| Additional infrastructure | None |

One distinction we should remember throughout our design is that **outbound delivery ordering and business conflict resolution are separate problems**. A portal sequence number orders our outgoing requests. It cannot establish whether a Salesforce user's edit should win over a portal user's edit.

---

Before finalizing this approach, there is another failure scenario I would like us to consider.

Suppose our backend claims ten events and marks them `PROCESSING`. It then crashes before sending them to Salesforce.

After restarting, our poller only selects `PENDING` events. Those ten events remain stuck in `PROCESSING` forever, and their subsequent edits are blocked.

How should we recover those events safely? We could explore **time-based leases, processing timeouts and recovery mechanisms** using PostgreSQL itself. This is the next problem introduced by our proposed concurrency approach.

---

## Turn 26

### User

what can be the best approach considering the future implementation


### Assistant

Considering our current requirements and future implementation, I would recommend **PostgreSQL-based event claiming with time-based leases, record-level ordering and bounded concurrency**.

This allows us to start with a single Node.js application and introduce multiple processing instances later without redesigning our entire synchronization mechanism.

Let's understand why.

## 1. Possible approaches to recovering stuck events

| Approach | Advantages | Problems | Recommendation |
|---|---|---|---|
| Reset all `PROCESSING` events on application startup | Very simple | Another instance might still be processing those events | Avoid |
| Periodically reset old `PROCESSING` events | Simple implementation | Can reclaim legitimate long-running requests | Limited |
| PostgreSQL advisory locks | Automatically released when the database session ends | Requires careful connection management and coordination | Consider later |
| Time-based leases | Durable, recoverable and supports multiple instances | Requires expiry and ownership management | **Recommended** |
| External message broker | Built-in delivery and acknowledgement mechanisms | Additional infrastructure and operational complexity | Defer |

## 2. What is a time-based lease?

A lease gives a processor temporary ownership of an event.

For example, when our backend claims an event, it effectively says:

> I am processing this event for the next 15 seconds. Other processors should leave it alone during this period.

If processing finishes successfully, the event is marked completed.

If the application crashes, the lease eventually expires, allowing recovery.

We could extend our existing outbox table with a few columns.

| Column | Purpose |
|---|---|
| `id` | Unique event identifier |
| `record_id` | Associated customer or contact |
| `object_type` | Customer or contact |
| `sequence_no` | Outbound ordering within the record |
| `payload` | Changed fields |
| `status` | Current processing state |
| `lease_token` | Unique ownership token for this processing attempt |
| `lease_until` | When temporary ownership expires |
| `retry_count` | Number of retries |
| `next_retry_at` | Earliest permitted retry time |

These are proposed fields. We can finalize them when designing `04-data-model.md`.

## 3. How would it work?

```mermaid
sequenceDiagram
    participant A as Processor A
    participant DB as PostgreSQL
    participant B as Processor B
    participant SF as Salesforce

    A->>DB: Claim event E1 for 15 seconds
    DB-->>A: Ownership granted

    Note over A: Application crashes before sending

    B->>DB: Look for eligible events
    DB-->>B: E1 still leased

    Note over DB: Lease expires

    B->>DB: Reclaim E1 with new token
    DB-->>B: Ownership granted

    B->>SF: Send update
    SF-->>B: Success
    B->>DB: Mark E1 completed using token
```

Processor A and Processor B can represent separate application instances or the same application before and after a restart.

The lease duration of 15 seconds is illustrative. We must choose it alongside our API timeout and 30-second synchronization requirement.

## 4. What happens if an old processor comes back?

This is an important edge case.

Suppose:

1. Processor A claims E1.
2. Processor A becomes temporarily unresponsive.
3. Its lease expires.
4. Processor B reclaims E1.
5. Processor A resumes execution.

Now two processors might believe they own the same event.

That is why I recommend having a unique `lease_token` for every claim.

```sql
UPDATE sync_outbox
SET status = 'COMPLETED',
    lease_until = NULL,
    lease_token = NULL
WHERE id = $1
  AND lease_token = $2
  AND status = 'PROCESSING';
```

If another processor has reclaimed the event, the old processor's token no longer matches. Its database update affects zero rows.

**Important limitation:** This protects our PostgreSQL state. It cannot prevent a previously issued Salesforce request from completing after the lease expires.

We still need idempotency and a strategy for handling uncertain API outcomes before allowing dependent edits to proceed.

## 5. How would we maintain ordering with leases?

Consider our outbox:

| Event | Record | Sequence | Status | Eligible? |
|---|---|---:|---|---|
| E1 | 101 | 1 | PROCESSING | No |
| E2 | 101 | 2 | PENDING | No |
| E3 | 101 | 3 | PENDING | No |
| E4 | 102 | 1 | PENDING | Yes |
| E5 | 103 | 1 | PENDING | Yes |

If E1's lease expires, E1 becomes eligible for recovery first.

E2 and E3 remain blocked until E1's outcome is safely resolved.

Meanwhile, Contacts 102 and 103 can continue independently.

This gives us:

- Record-level ordering.
- Parallel processing across independent records.
- Recovery after crashes.
- Support for multiple processing instances.
- Durable tracking of unresolved work.

## 6. Proposed event lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING

    PENDING --> PROCESSING: Claim with lease

    PROCESSING --> COMPLETED: Salesforce confirms success

    PROCESSING --> RETRY_WAIT: Confirmed temporary failure
    RETRY_WAIT --> PENDING: Retry becomes due

    PROCESSING --> RECOVERY: Lease expires or outcome unknown

    RECOVERY --> COMPLETED: Previous success confirmed
    RECOVERY --> PENDING: Safe to retry
    RECOVERY --> BLOCKED: Cannot establish outcome

    PROCESSING --> BLOCKED: Permanent rejection

    BLOCKED --> PENDING: Issue resolved

    COMPLETED --> [*]
```

We can simplify the number of stored statuses during implementation if timestamps and other columns already express some of these states.

## 7. How will this help us scale in the future?

### Current implementation

```mermaid
flowchart LR
    subgraph Node["Single Node.js Application"]
        API[Portal API]
        Worker[Background Sync]
    end

    API --> DB[(PostgreSQL)]
    Worker <-->|Claim using leases| DB
    Worker --> SF[Salesforce]
```

### Possible future implementation

```mermaid
flowchart LR
    API[Portal API] --> DB[(PostgreSQL)]

    DB <-->|Claim events| W1[Sync Worker 1]
    DB <-->|Claim events| W2[Sync Worker 2]
    DB <-->|Claim events| W3[Sync Worker 3]

    W1 --> RL[Shared Rate Limiter]
    W2 --> RL
    W3 --> RL

    RL --> SF[Salesforce]
```

We could eventually deploy background processing independently if workload or operational requirements justify it.

The existing outbox, record ordering and lease mechanism would remain useful. We would need to coordinate rate limiting across instances.

## 8. What complexity are we accepting?

| New challenge | How we would address it |
|---|---|
| Lease expires during legitimate processing | Configure request timeouts and appropriate lease duration |
| Old processor resumes | Validate ownership tokens |
| Application crashes after Salesforce accepts a request | Idempotency and outcome verification |
| Earlier event permanently fails | Explicit resolution and alerting policy |
| Multiple processors claim work | Short PostgreSQL transactions with `SKIP LOCKED` and record eligibility checks |
| Multiple processors exceed Salesforce quota | Globally coordinated rate limiting when scaling |

## 9. My recommended starting configuration

| Parameter | Proposed value |
|---|---|
| Event discovery | Polling every 1 second |
| Ordering | Per record |
| Maximum concurrency | 10 active Salesforce requests |
| Claim size | Based on available processing slots |
| Claim mechanism | PostgreSQL `FOR UPDATE SKIP LOCKED` |
| Recovery mechanism | Time-based lease with ownership token |
| API request timeout | 5 seconds, provisional |
| Lease duration | 15 seconds, provisional |
| Operational rate limit | 80 requests/sec, provisional |
| External infrastructure | None |

I would avoid introducing lease heartbeats initially because our Salesforce requests are expected to be short-lived. We can revisit that if actual request durations justify it.

---

**My recommendation is to adopt the lease-based approach.** The additional database columns and recovery logic are a reasonable trade-off for reliability and future scalability.

However, before we finalize the entire concurrency mechanism, I would prioritize discussing **idempotency**.

We have already solved how to remember pending work. Leases help us recover abandoned work. But neither guarantees that Salesforce will apply an operation only once.

That is particularly dangerous when creating customers and contacts, where a duplicate request could create an entirely new record.

---

## Turn 27

### User

let prioritize idempotency and finalize this approach  also update the required documents as well 
then we will move to next 
also lets keep it fast as we need to complete whole design things asap


### Assistant · progress

I’ll verify what Salesforce supports for safe retries, then document the idempotency rules and finalize the lease and ordering approach in the relevant files.

### Assistant · progress

The design now distinguishes a crash before sending from a lost reply after Salesforce may have accepted the write. I’m documenting the Salesforce capabilities that safe recovery depends on, including a unique portal ID for each customer and contact.

### Assistant

Finalized the **lease-based concurrency and idempotency approach** in our design documents.

| Document | Updates |
|---|---|
| [02 — Assumptions](H:/Learnings/tequity-two-way-sync/docs/02-assumptions-and-questions.md) | Salesforce External ID and lost-response recovery assumptions |
| [03 — System Design](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md) | Record ordering, concurrency, lease recovery and idempotency sequence diagram |
| [04 — Data Model](H:/Learnings/tequity-two-way-sync/docs/04-data-model.md) | Required identifiers, ownership tokens, constraints and indexes |
| [05 — API Contracts](H:/Learnings/tequity-two-way-sync/docs/05-api-contracts.md) | Idempotency keys, duplicate requests and uncertain API outcomes |
| [06 — Design Decisions](H:/Learnings/tequity-two-way-sync/docs/06-design-decisions.md) | Decisions 06 and 07, alternatives and trade-offs |

**Our agreed design so far**

| Concern | Approach |
|---|---|
| Partial failure | Transactional outbox |
| Event discovery | One-second polling |
| Event coalescing | Deferred |
| Ordering | Sequential per record |
| Concurrency | 10 concurrent requests initially |
| Event claiming | PostgreSQL `SKIP LOCKED` with ordering checks |
| Crash recovery | 15-second lease with ownership token |
| API timeout | 5 seconds initially |
| Duplicate webhook | Unique Salesforce event ID |
| Duplicate portal save | Idempotency key |
| Duplicate Salesforce creation | Unique External ID and verification |
| Uncertain update | Verify before retrying |

The timeout, concurrency and lease values are initial settings.

One important dependency remains. Salesforce supports [External ID operations](https://developer.salesforce.com/docs/platform/api-rest/guide/resources-sobject-upsert-patch.html) and [conditional updates](https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-conditional-requests.html). Our client's configuration and ability to verify individual outgoing edits still require confirmation.

**Next, let's finalize rate limiting.** We need to enforce the 100 requests/second cap across normal requests, retries and recovery calls, while keeping our current infrastructure simple.

---

## Turn 28

### User

how we can achieve this rate limiting which approach we can use 


### Assistant

Given our requirements, I would recommend starting with an **in-memory sliding window rate limiter inside our existing Node.js backend**, with a configurable limit of 80 requests per second.

Let's evaluate the alternatives before finalizing it.

## 1. What exactly do we need to control?

According to our problem statement:

- Salesforce permits a maximum of **100 requests per second**.
- Retries count towards this limit.
- Incoming webhooks are excluded.
- If Salesforce asks us to slow down, we must slow down and retain pending work.
- During outage recovery, we should process the backlog as quickly as permitted.

We also need to ensure that our concurrency controller and rate limiter work together.

| Controller | Responsibility |
|---|---|
| Concurrency limiter | Maximum 10 simultaneous Salesforce requests |
| Rate limiter | Maximum 80 Salesforce requests started within any rolling second |
| Record ordering | Maximum one active request per record |

These are three independent controls.

## 2. Possible rate-limiting algorithms

### Approach A — Fixed Window Counter

Divide time into one-second windows and reset the counter at the beginning of every second.

```text
10:00:00 - 10:00:01 → Allow 80 requests
10:00:01 - 10:00:02 → Allow 80 requests
10:00:02 - 10:00:03 → Allow 80 requests
```

**Advantages**

- Simple implementation.
- Constant memory usage.
- Minimal processing overhead.

**Problem — Boundary bursts**

Suppose we send:

```text
10:00:00.950 → 80 requests
10:00:01.050 → 80 requests
```

Both fixed windows permit these requests.

However, we have sent **160 requests within 100 milliseconds**.

Since our problem statement doesn't specify how Salesforce measures its rate-limit window, I would avoid this approach.

### Approach B — Sliding Window Log

Maintain the timestamps of recently started requests.

Before sending a new request:

1. Remove timestamps older than one second.
2. Count the remaining timestamps.
3. If fewer than 80 remain, allow the request and record its start time.
4. Otherwise, wait until the oldest timestamp expires.

Let's understand this using a smaller limit of five requests per second.

| Request time | Requests within previous second | Decision |
|---|---:|---|
| 0 ms | 0 | Allow |
| 100 ms | 1 | Allow |
| 200 ms | 2 | Allow |
| 300 ms | 3 | Allow |
| 400 ms | 4 | Allow |
| 500 ms | 5 | Wait |
| 1,000 ms | 4 | Allow |

```mermaid
flowchart TD
    A[Request ready] --> B[Remove expired timestamps]
    B --> C{Under rate limit?}
    C -->|Yes| D[Record request start time]
    D --> E[Call Salesforce]
    C -->|No| F[Wait for earliest available slot]
    F --> B
```

**Advantages**

- Enforces a precise rolling-window limit on request starts.
- Prevents fixed-window boundary bursts.
- Relatively simple implementation.
- Configurable rate limit.
- Requires very little memory at our scale.

**Disadvantages**

- Maintains individual request timestamps.
- Allows bursts within the permitted limit.
- An in-memory implementation requires coordination if we introduce multiple sending instances.
- Restarting the process clears its in-memory timestamps.

For our initial limit, we only need to retain up to 80 recent timestamps.

### Approach C — Token Bucket

Imagine a bucket containing 80 tokens.

- Every Salesforce request consumes one token.
- Tokens are replenished at 80 tokens per second.
- When the bucket is empty, requests wait.
- Unused tokens accumulate up to the bucket capacity.

```mermaid
flowchart TD
    A[Refill 80 tokens/sec] --> B[Token Bucket]
    C[Outgoing request] --> D{Token available?}
    B --> D
    D -->|Yes| E[Consume token]
    E --> F[Call Salesforce]
    D -->|No| G[Wait]
    G --> D
```

**Advantages**

- Efficient implementation.
- Supports controlled bursts.
- Flexible during fluctuating traffic.

**Disadvantages**

- Requires careful configuration of bucket capacity.
- A full bucket combined with continuous replenishment can exceed a strict rolling-second limit.

For example, with 80 stored tokens and a refill rate of 80 per second, we could send substantially more than 100 requests during a rolling second.

I would avoid this configuration for our assessment.

### Approach D — Leaky Bucket / Paced Sending

Instead of allowing bursts, we distribute requests evenly over time.

At 80 requests per second:

```text
1,000 milliseconds / 80 requests = 12.5 ms per request
```

We permit one new request approximately every 12.5 milliseconds.

```text
Request 1 →   0.0 ms
Request 2 →  12.5 ms
Request 3 →  25.0 ms
Request 4 →  37.5 ms
Request 5 →  50.0 ms
```

Requests can still execute concurrently.

**Advantages**

- Predictable outgoing traffic.
- Prevents sudden bursts.
- Small memory requirement.

**Disadvantages**

- Introduces spacing delays even when spare capacity exists.
- Requires careful timer scheduling.
- Can increase the time needed to dispatch a newly available batch.

This is also a reasonable choice for our system.

## 3. Comparing the approaches

| Criteria | Fixed Window | Sliding Window | Token Bucket | Paced Sending |
|---|---|---|---|---|
| Implementation complexity | Low | Low–Medium | Medium | Low–Medium |
| Memory usage | O(1) | O(limit) | O(1) | O(1) |
| Strict rolling-second control | No | Yes | Configuration dependent | Yes, with correct spacing |
| Supports bursts | Yes | Within limit | Yes | No |
| Additional infrastructure | No | No | No | No |
| Suitability for our system | Moderate | **High** | Moderate | High |

## 4. How would it fit into our architecture?

We can implement the rate limiter as a shared TypeScript module inside our existing Node.js backend.

```mermaid
flowchart TD
    DB[(PostgreSQL Outbox)]

    subgraph Backend["Node.js Backend"]
        P[Polling]
        O[Record ordering and claiming]
        C[Concurrency controller]
        R[Shared sliding window rate limiter]
        A[Salesforce API client]
        V[Recovery and verification requests]

        P --> O
        O --> C
        C --> R
        V --> R
        R --> A
    end

    DB --> P
    O --> DB
    A -->|REST API| SF[Salesforce]
    SF -->|Response| A
    A -->|Update delivery outcome| DB
```

All outgoing Salesforce requests must pass through the same rate limiter.

This includes:

- Customer creation.
- Contact creation.
- Customer and contact updates.
- Retries.
- Recovery requests.
- Verification requests after uncertain outcomes.

The limiter should grant permission immediately before dispatching the HTTP request. We should avoid claiming large batches that might exhaust their leases while waiting for rate-limit capacity.

## 5. Why choose 80 requests per second?

The assignment allows us to choose how far below the maximum limit we operate.

```text
Salesforce hard limit       = 100 requests/sec
Our operational limit      =  80 requests/sec
Safety margin               =  20 requests/sec
```

The 20% margin is a provisional engineering choice to accommodate timing variations and unexpected conditions. Retries and recovery calls must still fit inside our operational limit.

However, our effective throughput also depends on concurrency.

| Average API latency | Concurrency | Theoretical capacity | Effective maximum with limiter |
|---|---:|---:|---:|
| 50 ms | 10 | 200/sec | 80/sec |
| 100 ms | 10 | 100/sec | 80/sec |
| 200 ms | 10 | 50/sec | 50/sec |
| 500 ms | 10 | 20/sec | 20/sec |
| 1,000 ms | 10 | 10/sec | 10/sec |

This is important for our future outage recovery calculation.

We cannot simply assume we will achieve 80 requests per second because our rate limiter permits it.

## 6. What if Salesforce asks us to slow down?

Even with our configured limit, Salesforce might throttle our requests.

Our proposed behavior would be:

1. Detect the throttling response.
2. Pause outgoing requests globally for the affected Salesforce integration.
3. Respect the server-provided retry delay when available.
4. Otherwise, use exponential backoff with jitter.
5. Retain pending events in PostgreSQL.
6. Resume gradually at a reduced rate.
7. Increase the rate as Salesforce starts accepting requests again.

We should avoid allowing every failed event to independently retry at the same moment, which could create another traffic spike.

## 7. What happens when we scale horizontally?

This is the main limitation of an in-memory rate limiter.

Suppose we introduce three backend instances.

```mermaid
flowchart LR
    A[Instance 1<br/>80 requests/sec] --> SF[Salesforce]
    B[Instance 2<br/>80 requests/sec] --> SF
    C[Instance 3<br/>80 requests/sec] --> SF
```

```text
Total possible requests = 3 × 80
                        = 240 requests/sec
```

Each instance follows its own limit, but collectively they violate Salesforce's quota.

We have several future options.

| Approach | Advantage | Disadvantage |
|---|---|---|
| Single active outbound sender | Simple global coordination | Requires failover coordination |
| Divide quota between instances | Easy to understand | Inefficient utilization and difficult dynamic scaling |
| PostgreSQL-based shared limiter | Uses existing infrastructure | Additional database contention |
| Redis-based distributed limiter | Efficient shared rate limiting | Additional infrastructure and failure handling |

For our current architecture, I would keep one active outbound sending process with an in-memory limiter. On startup or sender takeover, we can wait one full second before dispatching requests, assuming the previous sender has stopped, to avoid overlapping its previous rate window.

We can revisit distributed rate limiting when multiple active senders become necessary.

## 8. My recommendation

| Design parameter | Proposed decision |
|---|---|
| Algorithm | Sliding Window Log |
| Implementation | Shared in-memory TypeScript module |
| Window size | 1,000 ms |
| Salesforce hard limit | 100 requests/sec |
| Operational limit | 80 requests/sec |
| Maximum concurrency | 10 initially |
| Retry requests | Counted within the same limit |
| Throttling | Global cooldown and adaptive backoff |
| Restart protection | One-second startup cooldown |
| Additional infrastructure | None |

I would finalize this approach for our initial design.

**One thing we should discuss next is whether ten concurrent requests are sufficient during outage recovery.** At our assumed 200 ms API latency, they provide only 50 requests per second. Increasing concurrency to 16 would theoretically allow us to utilize the full operational limit of 80 requests per second, making a significant difference to our six-hour backlog recovery time.

---

## Turn 29

### User

you know what you can use Radis here because scaling horizontally and having headrace of limiter in the same service I dont want 


### Assistant · progress

I’ll update the design to use Redis for one shared Salesforce rate limit across backend instances. I’ll also document what happens if Redis becomes unavailable or loses its recent request history.

### Assistant

Agreed. Since we want horizontal scalability, we'll use **Redis as a distributed rate limiter** shared across all backend instances.

## Updated architecture

```mermaid
flowchart LR
    UI[React Frontend] --> API

    subgraph Backend["Node.js Backend Instances"]
        API[Portal API]
        W1[Sync Processor 1]
        W2[Sync Processor 2]
        W3[Sync Processor 3]
    end

    API --> DB[(PostgreSQL)]
    DB --> W1 & W2 & W3

    W1 & W2 & W3 <-->|Request permission| R[(Redis)]

    W1 & W2 & W3 -->|REST API| SF[Salesforce]
    SF -->|Webhook| API
```

## How it works

Every backend instance requests permission from Redis before calling Salesforce.

| Backend instance | Requests in rolling second |
|---|---:|
| Instance 1 | 35 |
| Instance 2 | 25 |
| Instance 3 | 20 |
| **Total** | **80** |

Once the shared limit is reached, all instances must wait for capacity.

We'll use a **Redis Sorted Set with a Lua script** to check and grant permissions atomically, preventing concurrent instances from consuming the same remaining slot. [Redis Lua documentation](https://redis.io/docs/latest/develop/programmability/eval-intro/)

## Finalized rate-limiting decisions

| Parameter | Decision |
|---|---|
| Algorithm | Sliding Window Log |
| Storage | Redis |
| Atomic execution | Lua script |
| Operational limit | 80 requests/sec initially |
| Hard limit | 100 requests/sec |
| Concurrency | 10 per backend instance initially |
| Retries | Included |
| Throttling | Shared cooldown |
| Redis unavailable | Pause outbound synchronization |
| Pending work | Retained in PostgreSQL |

The main trade-off we accept is that Redis becomes an additional infrastructure dependency. If Redis goes down, portal users can continue saving their changes, while outbound synchronization waits for recovery. Redis failover also requires protection against losing recent rate-limit state.

I've updated both documents:

- [System Design — Architecture and distributed rate limiting](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md)
- [Design Decisions — ADR 08](H:/Learnings/tequity-two-way-sync/docs/06-design-decisions.md:72)

**Next, I suggest we finalize field-level conflict resolution and out-of-order event handling.** These are closely related and form the core correctness rules of our two-way synchronization system.

---

## Turn 30

### User

before we move next commit the current file changes in github


### Assistant · progress

I’ll check the current changes, branch, and GitHub remote, then commit the design work and push it to GitHub.

### Assistant · progress

Committed the five design files as `3a17a42`. I also found six earlier local design commits on `master`. I’ll push all seven together so GitHub preserves the full history.

### Assistant

Committed all five modified documents and verified that GitHub's `master` branch is up to date.

**Commit:** [`3a17a42`](https://github.com/Sachin-Prasad-29/tequity-two-way-sync/commit/3a17a4219f3abea636a8bce1637b8dae0a6a776b)

**Message:** `docs: define ordered outbox claims, idempotent retries and shared Redis rate limiting`

All previous commits are preserved. The working directory is clean.

---

## Turn 31

### User

what next we can pick now ?


### Assistant

I would pick **field-level conflict resolution and out-of-order event handling** next. These are the most important remaining correctness problems in our system.

Here's where we currently stand.

| Design area | Status |
|---|---|
| Requirements and assumptions | ✅ Completed |
| System context and high-level architecture | ✅ Established |
| Transactional outbox | ✅ Decided |
| Polling and event discovery | ✅ Decided |
| Concurrency and record-level ordering | ✅ Decided |
| Idempotency and lease recovery | ✅ Decided |
| Distributed rate limiting | ✅ Decided |
| Field-level conflict resolution | 🔴 Next |
| Duplicate and out-of-order webhooks | 🟡 Partially covered |
| Sync loop prevention | 🟡 Partially covered |
| Retry and failure handling | 🟡 Partially covered |
| Six-hour outage recovery and calculations | ⏳ Pending |
| Detailed database design and ER diagram | ⏳ Pending |
| API contracts and sequence diagrams | ⏳ Pending |
| Monitoring and alerting | ⏳ Pending |

## Next problem — Conflict resolution

We need to solve five scenarios.

| Scenario | Example | Challenge |
|---|---|---|
| Different fields, different systems | Salesforce changes phone, portal changes city | Preserve both changes |
| Same field, different systems | Salesforce sets Delhi, portal sets Pune | Decide which value wins |
| Same field, same system | Two finance users update city simultaneously | Handle concurrent saves |
| Out-of-order events | Older webhook arrives after newer webhook | Prevent stale overwrites |
| Pending outbound conflict | Portal update is pending while Salesforce receives a newer edit | Prevent sending obsolete changes |

We should also consider clock differences, identical timestamps and maintaining complete edit history.

## Approaches we should evaluate

1. Record-level Last Write Wins (LWW).
2. Field-level Last Write Wins.
3. Source-based priority.
4. Version-based conflict resolution.
5. Hybrid conflict resolution.

My initial preference is **field-level Last Write Wins with deterministic tie-breaking**, but we should challenge it against all five scenarios before finalizing it.

This decision will directly influence our database schema, inbound processing, outbound eligibility checks, audit history and outage recovery.

I suggest we solve conflict resolution first, followed by loop prevention, retries and outage recovery. Then we'll have enough clarity to finalize our detailed database and API designs.

---

## Turn 32

### User

I also think field level last write is good approach  how we can achivee this


### Assistant

We can achieve **Field-Level Last Write Wins (LWW)** by maintaining the last accepted edit information for each individual field.

The main idea is that every field has its own independent update history and current winning edit.

## 1. Why field-level instead of record-level?

Consider a contact with the following initial state.

| Field | Value | Last updated |
|---|---|---|
| Name | Rahul | 10:00:00 |
| Phone | 111 | 10:00:00 |
| City | Delhi | 10:00:00 |

Two users make independent changes.

| Time | Source | Change |
|---|---|---|
| 10:01:00 | Salesforce | Phone → 222 |
| 10:01:05 | Portal | City → Noida |

With record-level LWW, accepting an entire newer record could overwrite the phone change.

With field-level LWW, we compare each changed field independently.

| Field | Final value | Last updated | Source |
|---|---|---|---|
| Name | Rahul | 10:00:00 | Salesforce |
| Phone | 222 | 10:01:00 | Salesforce |
| City | Noida | 10:01:05 | Portal |

Both changes survive.

## 2. What additional data do we need?

Currently, our customer and contact tables store business data. We also need to remember which edit currently owns each field's value.

There are three ways we could achieve this.

### Approach A — Additional timestamp columns

```text
contacts
├── id
├── full_name
├── full_name_updated_at
├── phone
├── phone_updated_at
├── email
├── email_updated_at
├── city
├── city_updated_at
├── owner
└── owner_updated_at
```

**Advantages**

- Simple implementation.
- No additional joins.

**Disadvantages**

- Additional columns for every field.
- More columns needed for source and tie-breaking information.
- Schema becomes harder to maintain as fields increase.

### Approach B — JSONB metadata column

PostgreSQL allows us to store structured metadata using JSONB.

```json
{
  "phone": {
    "updatedAt": "2026-11-02T10:01:00Z",
    "source": "SALESFORCE",
    "eventId": "evt_101"
  },
  "city": {
    "updatedAt": "2026-11-02T10:01:05Z",
    "source": "PORTAL",
    "eventId": "evt_102"
  }
}
```

We could add a `field_metadata` column to both business tables.

**Advantages**

- Flexible structure.
- No additional table.
- Business data and metadata can be updated together.

**Disadvantages**

- More complicated queries and validation.
- Concurrent modifications require careful handling.
- Updating metadata can rewrite the JSONB value.

### Approach C — Separate field state table

We maintain a dedicated table called `field_sync_state`.

| Record type | Record ID | Field | Last changed at | Source | Event ID |
|---|---|---|---|---|---|
| Contact | 101 | phone | 10:01:00 | Salesforce | evt_101 |
| Contact | 101 | city | 10:01:05 | Portal | evt_102 |
| Contact | 101 | email | 10:00:00 | Portal | evt_099 |

Conceptually:

```mermaid
flowchart LR
    C[(Contacts)] --> FS[(Field Sync State)]
    CU[(Customers)] --> FS
    C --> H[(Edit History)]
    CU --> H
```

| Table | Responsibility |
|---|---|
| `customers` / `contacts` | Current business values |
| `field_sync_state` | Information used to determine which edit wins |
| `edit_history` | All accepted edits, including losing edits |
| `sync_outbox` | Pending outbound synchronization |

**Advantages**

- Explicit field-level tracking.
- Relational constraints and indexing.
- Easier to query individual field metadata.
- Independent of the number of business columns.

**Disadvantages**

- Additional table and database operations.
- More storage.
- Requires transactional consistency with business records.

At five million records, assuming three to six tracked fields per record, we could have approximately **15–30 million field-state rows**.

That is a meaningful storage consideration when comparing this approach with JSONB.

## 3. How do we decide which edit wins?

We already have two timestamp sources agreed in our assumptions.

| Source | Trusted timestamp | Actor |
|---|---|---|
| Salesforce | `occurredAt` | `changedBy` |
| Portal | Server-generated `savedAt` | Authenticated user |

For every incoming field change, we compare its timestamp against the stored timestamp for that field.

```mermaid
flowchart TD
    A[Incoming edit] --> B[Check event identity]
    B --> C{Duplicate?}
    C -->|Yes| D[Acknowledge without reapplying]
    C -->|No| E[Evaluate each changed field]
    E --> F{Compare timestamps}

    F -->|Newer| G[Accept incoming value]
    F -->|Older| H[Preserve current value]
    F -->|Equal| I[Apply deterministic tie-breaker]

    I --> J[Select winning value]
    G --> K[Record edit history]
    H --> K
    J --> K

    K --> L[Commit transaction]
```

Regardless of which edit wins, we preserve the genuine edit in history.

## 4. Let's test our approach against different scenarios

### Scenario A — Same field, different systems

| Time | Source | City |
|---|---|---|
| 10:00:01 | Salesforce | Delhi |
| 10:00:03 | Portal | Mumbai |

**Winner:** Mumbai.

The portal edit has the later timestamp. Both edits remain in history.

### Scenario B — Out-of-order webhook

| Event | Occurred at | Received at | City |
|---|---|---|---|
| E1 | 10:00:01 | 10:00:10 | Delhi |
| E2 | 10:00:05 | 10:00:06 | Mumbai |

E2 reaches us first, so we update the city to Mumbai.

When E1 arrives:

```text
Incoming timestamp = 10:00:01
Stored timestamp   = 10:00:05

Incoming < Stored
```

We retain Mumbai and record the earlier Delhi edit in history.

### Scenario C — One event contains multiple fields

Suppose the current field state is:

| Field | Current value | Timestamp |
|---|---|---|
| Phone | 222 | 10:00:10 |
| City | Delhi | 10:00:02 |

An incoming webhook contains:

```json
{
  "eventId": "evt_105",
  "occurredAt": "2026-11-02T10:00:05Z",
  "changedFields": {
    "phone": "111",
    "city": "Pune"
  }
}
```

We evaluate each field separately.

| Field | Comparison | Decision |
|---|---|---|
| Phone | 10:00:05 < 10:00:10 | Keep 222 |
| City | 10:00:05 > 10:00:02 | Accept Pune |

Final result:

```json
{
  "phone": "222",
  "city": "Pune"
}
```

This is one of the strongest reasons to use field-level conflict resolution.

### Scenario D — Both timestamps are identical

| Source | Timestamp | City |
|---|---|---|
| Salesforce | 10:00:05.000 | Delhi |
| Portal | 10:00:05.000 | Mumbai |

A timestamp alone cannot determine the winner.

We need a **deterministic tie-breaking rule** that produces the same result regardless of arrival order.

I propose the following comparison order:

1. Latest trusted timestamp wins.
2. If timestamps match across systems, prefer Salesforce as a provisional business rule.
3. If timestamps and source match, use a trusted source sequence where available. Otherwise use a stable event ID comparison as a deterministic fallback.

Salesforce priority is an assumption we need to agree on. We could equally choose portal priority.

An event ID comparison provides a reproducible result, although it cannot establish the actual chronological order of two edits.

## 5. How do we handle concurrent database updates?

Consider two requests arriving at practically the same moment.

Both read the existing field timestamp. Both decide their edit should win. Both attempt to update PostgreSQL.

This is a race condition.

We can solve it using our existing PostgreSQL transaction and row-locking mechanism.

```sql
BEGIN;

SELECT *
FROM contacts
WHERE id = 101
FOR UPDATE;

-- Read field metadata
-- Compare incoming edits
-- Update winning fields
-- Update field metadata
-- Insert edit history
-- Insert outbound work when required

COMMIT;
```

The second transaction waits until the first transaction completes and then evaluates against the latest committed state.

This also aligns with our existing record-level sequence allocation decision.

## 6. One critical challenge — Pending outbound conflicts

Consider this timeline.

```mermaid
sequenceDiagram
    participant P as Portal
    participant DB as PostgreSQL
    participant SF as Salesforce

    P->>DB: 10:00:01 City = Delhi
    Note over DB: Outbox event pending

    Note over SF: 10:00:05 City = Mumbai
    SF->>P: Webhook for Mumbai
    P->>DB: Accept Mumbai as newer value

    Note over DB: Older Delhi event still pending
```

If our background processor blindly sends Delhi, it overwrites the newer Salesforce value.

Therefore, before sending an outbound event, we must re-evaluate its eligible fields against newer conflicting Salesforce edits.

- If a newer Salesforce edit has won, suppress the obsolete outbound field.
- If other fields remain eligible, send those fields.
- If all fields have lost, mark the outbound event as superseded by conflict resolution.
- Preserve the original edit in history.

This is different from our deferred event coalescing optimization. Here, we are preventing a losing edit from overwriting a winning edit. Successive eligible portal edits still follow our agreed delivery order.

A conditional Salesforce update is also needed to protect against remote changes that happen between our local eligibility check and the API request.

## 7. What happens if clocks are different?

This is the main limitation of timestamp-based LWW.

Suppose the Salesforce clock is five seconds ahead of our portal clock.

| Actual time | Recorded time | Source | City |
|---|---|---|---|
| 10:00:01 | 10:00:06 | Salesforce | Delhi |
| 10:00:04 | 10:00:04 | Portal | Mumbai |

Although Mumbai was edited later in reality, Salesforce wins under timestamp-based LWW.

We cannot completely eliminate this problem when relying on independently generated timestamps.

Our design should explicitly acknowledge the clock synchronization assumption, preserve both edits and document the limitations of the conflict rule.

## 8. My recommendation

| Design area | Recommended approach |
|---|---|
| Conflict resolution | Field-level Last Write Wins |
| Metadata storage | Separate `field_sync_state` table |
| Salesforce timestamp | `occurredAt` |
| Portal timestamp | Server-generated `savedAt` |
| Equal timestamps | Deterministic source priority and stable tie-breaker |
| Concurrent database edits | PostgreSQL row-level locking |
| Losing edits | Preserve in audit history |
| Out-of-order events | Compare individual field timestamps |
| Stale outbound events | Revalidate eligible fields before sending |
| Remote concurrent changes | Conditional Salesforce updates |
| Additional infrastructure | None |

Before finalizing this, I think we should decide **whether we really need a separate `field_sync_state` table or whether our existing edit history table can efficiently provide the latest winning edit for each field**.

Unlike the outbox discussion, both of these are closely related to historical edits. With the right indexing, we might be able to eliminate an additional table. However, our five-million-record scale makes this a decision worth evaluating carefully.

---

## Turn 33

### User

I think one table should be enough for this this lets lock this and add required changes in document and move to next design area


### Assistant · progress

I’ll record the decision to use edit history for field ordering, including how to find the winning edit efficiently and how to handle ties. Then I’ll check which design area still needs discussion.

### Assistant · progress

The design now uses one indexed history table, with an example where a delayed webhook loses on phone but wins on city. I also found a first-sync edge case for the five million existing records. I’ll add it to the existing record-matching question and check the document links.

### Assistant

Locked **Field-Level Last Write Wins using a single `edit_history` table**. We'll use a composite index to retrieve the winning edit for each field.

Updated all five relevant documents.

| Document | Changes |
|---|---|
| [02 — Assumptions](H:/Learnings/tequity-two-way-sync/docs/02-assumptions-and-questions.md) | Timestamp ties and initial record alignment |
| [03 — System Design](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md) | Conflict resolution, stale outbound updates and out-of-order events |
| [04 — Data Model](H:/Learnings/tequity-two-way-sync/docs/04-data-model.md) | History indexes and winner lookup SQL |
| [05 — API Contracts](H:/Learnings/tequity-two-way-sync/docs/05-api-contracts.md) | Field validation and conditional update handling |
| [06 — Design Decisions](H:/Learnings/tequity-two-way-sync/docs/06-design-decisions.md) | ADR 09, including rejected alternatives and trade-offs |

Salesforce priority for identical cross-system timestamps remains a provisional business assumption.

## Next design area — Sync loop prevention

Consider this scenario:

```mermaid
sequenceDiagram
    participant P as Portal
    participant SF as Salesforce

    P->>SF: Update city to Noida
    SF-->>P: Webhook city changed to Noida
    P->>SF: Update city to Noida
    SF-->>P: Webhook city changed to Noida

    Note over P,SF: Potential infinite loop
```

We have four possible approaches.

| Approach | Mechanism | Limitation |
|---|---|---|
| Source-based filtering | Identify whether the change originated from Salesforce or the portal | Requires trustworthy origin information |
| Dedicated integration user | Recognize Salesforce changes made by our integration account | May hide legitimate automated changes |
| Value comparison | Ignore incoming values that already match | Can incorrectly suppress genuine edits and history |
| Correlation ID | Associate an outgoing operation with its returning webhook | Requires Salesforce to provide a reliable correlation mechanism |

**My recommendation is to combine source-based filtering with correlation IDs.**

The fundamental rule would be:

- A genuine portal edit creates outbound work.
- A genuine Salesforce edit updates our local database and history.
- A confirmed returning portal edit acknowledges the existing operation without creating another history entry or outbound operation.
- A conflict correction is explicitly scheduled only when the current winning value requires reconciliation.

However, there is one interesting challenge.

Suppose we send a city update to Salesforce, and Salesforce automation changes another field during that same operation.

```json
{
  "changedFields": {
    "city": "Noida",
    "owner": "Sales Manager"
  }
}
```

The city is our returning change, but the owner is a genuine Salesforce-side change.

If we ignore the entire webhook, we lose the owner update.

This is why I would prefer **field-level echo detection** together with our existing field-level conflict resolution. We should establish what Salesforce metadata is available to support this before finalizing the rule.

---

## Turn 34

### User

Okay we will do this field level echo detection also I want you to choose the best approached for other design area
which should be best suited for our system
show me the design are pending the problem and the solution which you choosing 
once I confirm we will add all in our documents and update the documents in needed
lets complete the document after that



### Assistant · progress

I’ll check the current documents against the assessment outline, then bring you one review list with the remaining problems, my recommended choices, and the trade-offs that need your confirmation.

### Assistant

Agreed. We'll adopt **field-level echo detection** for synchronization loop prevention.

I've reviewed our current documents against the assessment. We have already made most of the important architectural decisions. We can now finalize the remaining areas without introducing additional infrastructure.

Below is my proposed final design for your review. **I haven't modified any documents yet.**

## 1. Remaining design areas and recommended solutions

| Priority | Design area | Problem | Recommended solution |
|---|---|---|---|
| P0 | Sync loop prevention | Our updates return through Salesforce webhooks | Field-level echo detection using correlation IDs |
| P0 | Retry handling | Temporary failures, timeouts and throttling | Exponential backoff with jitter, persistent retry scheduling |
| P0 | Permanent failures | Invalid records can block subsequent edits indefinitely | PostgreSQL-backed failed-event management |
| P0 | Outage recovery | Six hours of pending outbound edits and missing inbound events | Durable outbox and incremental Salesforce change recovery |
| P0 | Record identity | Both systems have independent record IDs | Stable portal IDs and unique Salesforce External IDs |
| P0 | Customer-contact dependencies | Contact arrives before its customer | Dependency-aware processing |
| P1 | Salesforce availability | Repeated requests during prolonged outages | Lightweight circuit breaker |
| P1 | Webhook security | Unauthorized or manipulated requests | HTTPS, authenticated webhook verification and payload validation |
| P1 | Database design | Efficient storage and querying at production scale | Relational schema, targeted indexes and transactional writes |
| P1 | Data reconciliation | Undetected inconsistencies between systems | Incremental reconciliation using a durable checkpoint |
| P1 | Monitoring and alerting | Silent synchronization failures | Three actionable metrics with thresholds |
| P2 | Documentation completeness | Missing diagrams, interfaces and presentation | Complete existing seven documents |

## 2. Sync loop prevention

**Selected approach — Field-level echo detection with correlation IDs.**

Every outgoing operation receives a unique operation ID that remains stable across retries.

Suppose we send:

```json
{
  "operationId": "op_101",
  "changedFields": {
    "city": "Noida"
  }
}
```

Assume Salesforce provides matching correlation information in its webhook:

```json
{
  "eventId": "evt_501",
  "correlationId": "op_101",
  "changedFields": {
    "city": "Noida",
    "owner": "Sales Manager"
  }
}
```

Our backend processes each field independently.

| Field | Decision |
|---|---|
| City | Confirmed echo. Acknowledge without creating another user edit. |
| Owner | Independent Salesforce change. Apply normal conflict resolution and history rules. |

```mermaid
flowchart TD
    A[Incoming webhook] --> B{Duplicate event?}
    B -->|Yes| C[Acknowledge]
    B -->|No| D[Evaluate each changed field]
    D --> E{Confirmed outgoing edit?}
    E -->|Yes| F[Record delivery confirmation]
    E -->|No| G[Apply conflict resolution]
    G --> H[Update eligible fields and history]
    F --> I[Acknowledge after commit]
    H --> I
```

**Important dependency:** Salesforce must provide reliable correlation information. We'll explicitly document this assumption and the fallback for unverified events.

## 3. Retry and failure handling

**Selected approach — Persistent exponential backoff with jitter.**

We already have PostgreSQL outbox storage, so we can reuse it for retries.

### Failure classification

| Failure | Handling |
|---|---|
| HTTP 400 — Invalid data | Block and record validation error |
| HTTP 401 — Authentication expired | Refresh credentials and retry once |
| HTTP 403 — Permission denied | Block and alert, unless the error indicates a quota restriction |
| HTTP 404 — Record missing | Verify record mapping and reconcile |
| HTTP 412 — Precondition failed | Fetch latest changes and re-evaluate conflicts |
| HTTP 429 — Rate limited | Respect retry delay and activate shared cooldown |
| HTTP 5xx — Server failure | Retry confirmed failures and verify uncertain outcomes |
| Network timeout | Establish whether Salesforce accepted the operation before replaying |
| Application crash | Recover through lease expiry and outbox processing |

### Proposed retry schedule

| Retry | Base delay |
|---|---:|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |
| 5 | 16 seconds |
| 6 | 32 seconds |
| Subsequent | Maximum 60 seconds |

Add randomized jitter to prevent simultaneous retries.

Temporary failures remain durable until resolved. After repeated failures, we escalate and reduce retry frequency.

### Permanent failures

We'll introduce a `BLOCKED` status in the existing outbox.

An additional dead-letter queue is unnecessary at our current scale.

| Status | Meaning |
|---|---|
| `PENDING` | Ready for processing |
| `PROCESSING` | Claimed by a processor |
| `RETRY_WAIT` | Waiting for scheduled retry |
| `RECOVERY` | Previous delivery outcome is uncertain |
| `COMPLETED` | Successfully delivered |
| `SUPERSEDED` | Invalidated by conflict resolution |
| `BLOCKED` | Requires investigation or correction |

## 4. Circuit breaker

**Selected approach — Lightweight shared circuit breaker using existing Redis.**

### Problem

During a six-hour outage, continuously attempting Salesforce requests wastes resources and generates unnecessary retries.

### Solution

```mermaid
stateDiagram-v2
    [*] --> CLOSED

    CLOSED --> OPEN: Repeated availability failures
    OPEN --> HALF_OPEN: Cooldown expires
    HALF_OPEN --> CLOSED: Successful probe
    HALF_OPEN --> OPEN: Probe fails
```

| State | Behavior |
|---|---|
| Closed | Process requests normally |
| Open | Temporarily stop Salesforce calls |
| Half-open | Allow limited health-probe requests |

Proposed starting configuration:

- Open after five consecutive availability failures.
- Initial cooldown of 30 seconds.
- Increase cooldown progressively up to five minutes.
- Allow one shared recovery probe.
- Exclude business validation errors from availability failure counting.

Redis already coordinates our rate limiter, so this requires additional logic without another infrastructure component.

## 5. Outage recovery and calculations

We need to recover both directions independently.

### A. Portal → Salesforce recovery

All pending edits remain in PostgreSQL.

```text
Outage duration       = 6 hours
                      = 21,600 seconds

Portal edits/sec      = 20

Total pending edits   = 21,600 × 20
                      = 432,000
```

### Recommended recovery capacity

I recommend allowing two backend instances during recovery, each with ten concurrent requests, sharing our existing Redis rate limiter.

At an assumed 200 ms API response time:

```text
Theoretical capacity = 20 / 0.2
                     = 100 requests/sec

Operational limit    = 80 requests/sec
```

Proposed allocation:

| Traffic type | Requests/sec |
|---|---:|
| New portal edits | 20 |
| Recovery reads | 5 |
| Retry and verification allowance | 5 |
| Outbound backlog | 50 |
| **Total** | **80** |

```text
Outbound recovery time = 432,000 / 50
                       = 8,640 seconds
                       = 144 minutes
                       = 2 hours 24 minutes
```

This is a planning estimate under the assumed workload and sustained throughput. Unused capacity should be available to other traffic.

### B. Salesforce → Portal recovery

**Selected approach — Incremental change retrieval with a persistent checkpoint.**

We assume Salesforce provides an accessible change history or replay mechanism containing individual edits.

```mermaid
flowchart LR
    SF[Salesforce change history] --> R[Recovery processing]
    R --> D[Duplicate detection]
    D --> C[Field-level conflict resolution]
    C --> DB[(PostgreSQL)]
    DB --> CP[Save recovery checkpoint]
```

We will:

1. Identify the last verified recovery checkpoint.
2. Retrieve missed Salesforce changes in pages.
3. Apply existing duplicate detection and conflict rules.
4. Advance the checkpoint only after successful database commits.
5. Verify remote changes before replaying potentially stale outbound work.

Assuming 200 historical edits per page and five recovery requests per second:

```text
Missed inbound edits = 20 × 21,600
                     = 432,000

Required API calls   = 432,000 / 200
                     = 2,160

Retrieval time       = 2,160 / 5
                     = 432 seconds
                     = 7.2 minutes
```

The page size and historical retrieval capability are assumptions. Actual completion time also depends on processing throughput, ongoing edits and ordering dependencies.

**If Salesforce only exposes current record values, complete historical recovery is impossible.** We'll explicitly document that limitation.

## 6. Customer and contact dependencies

**Selected approach — Foreign keys and dependency-aware processing.**

Suppose a contact creation reaches us before its associated customer.

| Scenario | Handling |
|---|---|
| Customer exists locally | Create the contact normally |
| Customer webhook is delayed | Retain the validated contact event for later processing |
| Portal customer has no Salesforce ID | Send customer creation first |
| Customer creation is temporarily failing | Delay dependent contact creation |
| Customer cannot be resolved | Block and flag for investigation |

This preserves referential integrity without creating incomplete placeholder customers.

## 7. Database design

I recommend the following seven core tables.

| Table | Responsibility |
|---|---|
| `customers` | Current customer information and Salesforce mapping |
| `contacts` | Current contact information and customer relationship |
| `edit_history` | Complete field history and conflict resolution |
| `sync_outbox` | Pending outbound events, leases and retries |
| `webhook_receipts` | Webhook deduplication and deferred inbound event processing |
| `portal_save_receipts` | Portal request idempotency |
| `sync_checkpoints` | Recovery and reconciliation progress |

```mermaid
erDiagram
    CUSTOMERS ||--o{ CONTACTS : owns
    CUSTOMERS ||..o{ EDIT_HISTORY : tracks
    CONTACTS ||..o{ EDIT_HISTORY : tracks
    CUSTOMERS ||..o{ SYNC_OUTBOX : generates
    CONTACTS ||..o{ SYNC_OUTBOX : generates
    WEBHOOK_RECEIPTS ||..o{ EDIT_HISTORY : originates
    PORTAL_SAVE_RECEIPTS ||..o{ EDIT_HISTORY : originates
    SYNC_CHECKPOINTS {
        string source
        string cursor
    }
```

This is a conceptual ER diagram. We'll define the exact foreign keys, polymorphic references, indexes, constraints and transactions in the data-model document.

### Storage scalability

- Unique indexes on Salesforce IDs.
- Composite indexes for field-history lookups.
- Partial indexes for pending outbox events.
- Indexes for expired leases.
- Independent cleanup of completed outbox entries.
- Evaluate history partitioning when measured growth justifies it.

I would avoid introducing database sharding at this stage.

## 8. API contracts and security

**Selected approach — HTTPS REST interfaces with authenticated, validated requests.**

| Interface | Purpose |
|---|---|
| `POST /api/customers` | Create customer |
| `PATCH /api/customers/:id` | Update customer |
| `POST /api/contacts` | Create contact |
| `PATCH /api/contacts/:id` | Update contact |
| `POST /webhooks/salesforce` | Receive Salesforce events |
| Salesforce record API | Create or update Salesforce records |
| Salesforce recovery API | Retrieve missed changes, subject to availability |

We'll document:

- Request and response payloads.
- Required and optional fields.
- Authentication and webhook verification.
- Field allowlists and validation.
- Idempotency keys.
- Correlation IDs.
- HTTP status codes and error responses.
- Timeout and retry behavior.

For inbound authentication, we'll confirm the available Salesforce webhook verification mechanism. Outbound calls will use the client's supported OAuth integration.

## 9. Data reconciliation

**Selected approach — Incremental reconciliation within existing background processing.**

Even when both systems appear healthy, some changes could be missed.

Schedule an incremental reconciliation check using the Salesforce recovery capability, provisionally every 15 minutes, with its requests counted against our shared API budget.

Compare changes since the last verified checkpoint and apply the same conflict resolution rules.

This provides a secondary recovery path. The normal webhook path remains responsible for achieving the 30-second deadline.

We would avoid repeatedly scanning all five million records.

## 10. Monitoring and alerting

The assessment explicitly requests three numbers and escalation thresholds.

I recommend these three.

| Metric | Warning | Critical |
|---|---|---|
| Oldest unsynchronized edit age during healthy operation | Greater than 20 seconds | Greater than 30 seconds |
| Outstanding outbound backlog | Greater than 600 events | Greater than 1,200 events and growing for 5 minutes during normal operation |
| Unresolved or permanently blocked events | Any blocked event | Any event blocked for more than 5 minutes |

At our assumed peak of 20 outbound edits per second, 600 events represent approximately 30 seconds of incoming work.

During a declared outage, we'd evaluate backlog growth and subsequent recovery against the expected drain rate to avoid repeatedly triggering normal-operation alerts.

## 11. Proposed final high-level architecture

This is a review diagram. Once approved, we'll update our existing architecture diagram.

```mermaid
flowchart LR
    Sales[Sales User] --> SF[Salesforce]
    Finance[Finance and Customer Success] --> UI[React Frontend]

    subgraph Portal["Tequity Portal"]
        UI --> API

        subgraph Node["Node.js + TypeScript Backend · Multiple Instances"]
            API[Portal API]
            WH[Webhook Handler]
            CR[Conflict Resolution]
            BG[Background Sync]
            RC[Recovery and Reconciliation]
            Client[Salesforce API Client]
        end

        API --> CR
        WH --> CR
        CR --> DB[(PostgreSQL)]

        BG <-->|Poll and claim| DB
        RC <-->|Checkpoint and changes| DB
        RC --> CR

        BG --> Client
        RC --> Client

        Client <-->|Rate limit and circuit breaker| Redis[(Redis)]
    end

    SF -->|HTTPS Webhooks| WH
    Client -->|HTTPS REST API| SF
```

We retain our existing five main technology components.

- React
- Node.js with TypeScript
- PostgreSQL
- Redis
- Salesforce

The additional boxes represent logical responsibilities within our backend. We can introduce separate deployments later if operational requirements justify them.

## 12. Risk-based implementation order

This will go into section 3 of our system design.

| Order | Subproblem | Why this order |
|---:|---|---|
| 1 | Validate Salesforce capabilities and assumptions | Establish whether history, identity and recovery guarantees are achievable |
| 2 | Record identity and relationships | Every synchronization operation depends on correct matching |
| 3 | Field history and conflict resolution | Prevent incorrect overwrites and lost edits |
| 4 | Idempotency and loop prevention | Prevent duplicate effects and infinite synchronization |
| 5 | Transactional outbox | Prevent lost outbound changes |
| 6 | Ordering, concurrency and leases | Enable reliable parallel processing |
| 7 | Distributed rate limiting | Protect Salesforce API capacity |
| 8 | Retry handling and circuit breaker | Handle temporary and prolonged failures |
| 9 | Outage recovery and reconciliation | Restore consistency after missed or delayed changes |
| 10 | Monitoring and verification | Detect failures and validate performance guarantees |

---

## 13. Final documentation plan

Once you confirm, I'll complete all seven existing documents.

| Document | Remaining work |
|---|---|
| `01-requirements.md` | Review consistency with finalized design |
| `02-assumptions-and-questions.md` | Add essential Salesforce capability and recovery assumptions |
| `03-system-design.md` | Complete all 12 sections, architecture and Mermaid sequence diagrams |
| `04-data-model.md` | Complete ER diagram, schemas, indexes, constraints, transactions and retention |
| `05-api-contracts.md` | Complete interfaces, payloads, authentication, validation and errors |
| `06-design-decisions.md` | Record remaining decisions, rejected alternatives and trade-offs |
| `07-walkthrough.md` | Prepare the ten-minute interview presentation and architecture explanation |

I'll also ensure that terminology, calculations, table names and processing rules are consistent across the documents.

**My recommendation is to approve this direction**, with Salesforce-specific capabilities clearly marked as assumptions requiring client confirmation. It covers the assessment requirements while keeping the infrastructure manageable.

Shall we lock these decisions and complete the documentation?

---

## Turn 35

### User

lets agree with current requirement and approaches complete the documentation plan for all files
dont commit all at once make progressive commit and after the final commit I will review the document and may be we will be having some changes after that 


### Assistant · progress

I’ll finish the seven documents in progressive commits, starting with requirements and assumptions, then the system design, data model, API contracts, decisions, and walkthrough. I’ll check the recovery math, diagrams, and cross-references before the final commit.

### Assistant · progress

I’ve added acceptance checks for mixed webhooks, contacts arriving before their customer, and lost create responses. The recovery figures now have explicit assumptions about Salesforce history access, page size, and throughput.

### Assistant · progress

I found a timing detail in the recovery plan. If outbound sends wait for the 7.2-minute replay, another 8,640 portal writes arrive during that wait. The design now shows both the 144-minute outbound estimate and the staged estimate of about 154 minutes, with the assumptions behind each.

### Assistant · progress

The requirements and system design are in separate commits. I’ve added the seven-table model, including how a deferred contact resumes when its customer arrives and how an expired lease keeps an uncertain write from being sent twice. I’m checking the Mermaid diagrams with a temporary validator.

### Assistant · progress

All nine Mermaid diagrams and twelve JSON examples passed syntax checks. I’ve also separated the standard Salesforce record endpoints from the client-specific replay and field-correlation capabilities that still need confirmation. I’m finishing the decision log and the ten-minute walkthrough.

### Assistant · progress

The walkthrough is ready, and the checks passed for all 50 local links, the section headings, and the recovery arithmetic. I’ll make the walkthrough the fifth and final commit, then verify the working tree.

### Assistant

Completed all seven documentation files in **five progressive Git commits**. The working tree is clean and ready for your review.

| Document | Status |
|---|---|
| [01 — Requirements](H:/Learnings/tequity-two-way-sync/docs/01-requirements.md) | Complete |
| [02 — Assumptions and Questions](H:/Learnings/tequity-two-way-sync/docs/02-assumptions-and-questions.md) | Complete |
| [03 — System Design](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md) | All 12 sections completed |
| [04 — Data Model](H:/Learnings/tequity-two-way-sync/docs/04-data-model.md) | ER diagram, schemas, indexes and transactions |
| [05 — API Contracts](H:/Learnings/tequity-two-way-sync/docs/05-api-contracts.md) | Interfaces, payloads, validation and errors |
| [06 — Design Decisions](H:/Learnings/tequity-two-way-sync/docs/06-design-decisions.md) | 14 architectural decisions |
| [07 — Walkthrough](H:/Learnings/tequity-two-way-sync/docs/07-walkthrough.md) | Ten-minute presentation with speaker notes |

**Progressive commit history**

| Commit | Changes |
|---|---|
| `bbf50e3` | Requirements and assumptions |
| `d082076` | System design and outage recovery |
| `4512c20` | Database and API contracts |
| `d29debc` | Architectural decisions and trade-offs |
| `7552c17` | Final walkthrough |

**Validation completed**

- All 9 Mermaid diagrams passed syntax validation.
- All 12 JSON examples passed validation.
- All 50 internal documentation links were verified.
- Recovery calculations were independently checked.

The recovery estimate is **144 minutes for outbound backlog processing**, or approximately **154 minutes for staged recovery**, under our documented assumptions.

Salesforce-specific capabilities remain explicitly identified as assumptions requiring client confirmation.

The final commit is local, one commit ahead of `origin/master`. You can start reviewing from [03-system-design.md](H:/Learnings/tequity-two-way-sync/docs/03-system-design.md).

---

## Turn 36

### User

update the Readme file as well add small description about the which folder contain which type of data I will add ai-chat-history after that


### Assistant · progress

I’ll check the current folder names and update the root README with a short project description and folder guide, including where your chat history will go.

### Assistant

Updated the [README.md](H:/Learnings/tequity-two-way-sync/README.md) with a short project overview, quick navigation links, and a folder guide.

| Folder | Contents |
|---|---|
| `reference/` | Original assessment problem statement |
| `docs/` | All seven design documents |
| `ai-chat-history/` | Complete, unedited AI conversations |

All four links are verified. You can now add your AI chat history.

---

## Turn 37

### User

I want to add some images in afolder about final hld , data flow, which api will be used for that network call can you create that Image I will add that in Folder and push in github


### Assistant · progress

I’ll create a folder of GitHub-ready diagrams for the final architecture and both sync directions, with the API calls labeled on the arrows. I’ll check them against the latest design and API contracts before handing them over.

### Assistant · progress

I’ll make four PNGs: the high-level architecture, inbound flow, outbound flow, and an API reference. The reference will distinguish proposed portal routes from Salesforce’s record API and flag the recovery endpoint that still needs client confirmation.

### Assistant · progress

The architecture image is rendered. I’m using the same contact example as the walkthrough for the flow diagrams, so reviewers can follow the phone change from Salesforce and the city change from the portal through to their responses.

### Assistant

Created four high-resolution PNG images in the [images folder](H:/Learnings/tequity-two-way-sync/images), ready for GitHub.

| Image | Contents |
|---|---|
| [01 — High-Level Architecture](H:/Learnings/tequity-two-way-sync/images/01-high-level-architecture.png) | Components, network boundaries and communication paths |
| [02 — Inbound Data Flow](H:/Learnings/tequity-two-way-sync/images/02-inbound-sync.png) | Salesforce webhook to PostgreSQL |
| [03 — Outbound Data Flow](H:/Learnings/tequity-two-way-sync/images/03-outbound-sync.png) | React, backend, outbox, Redis and Salesforce |
| [04 — Network API Reference](H:/Learnings/tequity-two-way-sync/images/04-network-api-reference.png) | HTTP methods, endpoints and response codes |

**Architecture preview**

![High-level architecture](H:/Learnings/tequity-two-way-sync/images/01-high-level-architecture.png)

I also added an [images README](H:/Learnings/tequity-two-way-sync/images/README.md) so GitHub automatically displays all four diagrams when someone opens the folder.

Everything is ready for you to review, commit and push.

---

## Turn 38

### User

can you export this whole chat data everything as md or pdf file like command tools you send my input your output everything ?
yes or no 
will it contain all images as well ?


### Assistant

**Yes**, I can create a Markdown or PDF export containing your prompts, my responses, available tool commands and outputs, and accessible images.

**However**, I cannot guarantee a completely unedited export of every internal tool log, hidden system instruction, or inaccessible image.

---

## Turn 39

### User

Okay lets create a chat history only my input your output if images will not there not an issue 


### Assistant · progress

I’ll look for the saved conversation and export your prompts and my replies in order as Markdown under `ai-chat-history/`. I’ll preserve the wording and code blocks and leave out tool logs.
