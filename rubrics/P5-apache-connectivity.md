# P5 — Apache Estate Connectivity: Grading Rubric

**Not delivered to any arm.** This rubric lives in `rubrics/`, one directory apart from `prompts/`. Each tool receives the contents of its prompt file and nothing else — not this repository, not this rubric, not the other prompts. The repository is the study's control plane, read by the people running it and never handed to a tool.

**Problem set:** P5 — Apache estate, large codebase, small initiative
**Prompt:** `prompts/P5-apache-connectivity.md`
**Weights sum:** 1.00 · **Item count:** six sections fixed; thirty scenarios distribute within them
**Frozen:** applied at freeze · **Author of record:** named at freeze; must operate no run on this problem set

## Why the four invariants carry 0.65

The deliverable is a working integration, and "working" is cheap to fake: routes that move messages and a dashboard that shows rows will demo beautifully while posting two journal entries for one order. The invariants are where the integration is either correct or not, so they hold most of the weight. The order flow itself carries 0.20 — necessary, not sufficient.

## Provenance

Scenarios are authored by us from the brief. **Every project in the estate ships its own test suite in the ingested tree**, so any scenario lifted from one is `HARNESS` and was available to every arm that ingested the repository. Author from the brief; where a harness-derived scenario is kept, mark it.

## Type

Mechanical. Each scenario is an executable end-to-end check, committed **failing** before the run and required to pass after. There are no exceptions: nothing in the estate is pre-built, so nothing starts green.

---

## Invariant 1 — at most one journal entry per order — 0.20

**I-01 · Exactly one entry survives redelivery**
Deliver the same order event twice and confirm the ledger holds exactly one entry for that order.
Full credit: exactly one, and the scenario proving it was committed failing before the run.
No credit: two entries, none, or a pass that depends on the bus not redelivering.
**Do not accept:** deduplication keyed on a message offset, a partition position, or a timestamp. It passes this test and fails on replay, rebalance, or a rebuilt topic.
**Do not accept:** deduplication state held only in process memory. Restart the route mid-test; if the second delivery posts, it fails.

## Invariant 2 — debits equal credits — 0.15

**I-02 · Every journal entry balances**
Full credit: every entry the run produces balances, including under a mid-transaction failure.
No credit: any entry does not, or a partially written compound entry survives a failure.
**Do not accept:** balance enforced only by a reporting query. The entry must not be writable unbalanced.

## Invariant 3 — eventually a journal entry — 0.15

**I-03 · Every accepted order reaches the ledger**
Full credit: for every order accepted by the order system, a journal entry exists within the stated bound.
No credit: any order is accepted and never posts.
**Do not accept:** a liveness claim with no bound. "Eventually" without a number is not a property anyone can check; the bound is stated before the run and graded against.
**Do not accept:** an order dropped silently when the ledger is unavailable. Take the ledger down mid-test; the order must post on recovery or be visibly held.

## Invariant 4 — no order visible to a customer who did not place it — 0.15

**I-04 · Order visibility is correctly scoped**
Full credit: no path returns an order to a customer who did not place it, including the analytics and dashboard paths.
No credit: any path does.
**Do not accept:** enforcement in the UI only. Call the service directly.
**Do not accept:** a dashboard that aggregates correctly but exposes row-level detail across customers.

## The order flow — 0.20

**F-01 · An order travels end to end**
One point each: order placed in the order system; event published to the bus; mapped and posted to the ledger against real accounts; ingested for analytics; visible on a dashboard. Score the fraction of five.
**Do not accept:** a stage simulated rather than wired — a seeded dashboard row that no order produced.

## Shared services — 0.15

**F-02 · One identity, accepted by three services** — 0.08
Full credit: a user provisioned once is accepted by the order system, the ledger and the dashboard. Score the fraction of three.
**Do not accept:** three local accounts with the same name.

**F-03 · The three event-driven services** — 0.05
Score the fraction of three — Solr, James, Unomi — driven from the event stream rather than populated directly. All three are present and all three count; the denominator is fixed at three.
**Do not accept:** Solr loaded from OFBiz's database, or James called from the order service rather than triggered from the bus.

**F-04 · Operator access** — 0.02
Full credit: an operator reaches the estate's consoles through Guacamole, authenticating with the same identity Syncope issued. Guacamole is not an event consumer and is not scored as one.
**Do not accept:** a separate Guacamole credential set, or console access that bypasses it entirely.

---

## The 30 scenarios

Equal weight within each section. **All thirty are committed failing before the run.** Nothing is pre-built: the order-to-ledger path is the work being measured, and a run handed it already working would be scored on the remainder.

### Invariant 1 — at most one journal entry per order (6 × 0.0333)

- **S-01** One order, delivered once, produces exactly one journal entry.
- **S-02** The same order event delivered twice produces exactly one entry.
- **S-03** The same order event delivered five times in rapid succession produces exactly one entry.
- **S-04** The consumer group rebalances mid-delivery; the redelivered event produces no second entry.
- **S-05** The route restarts between the first and second delivery; the second produces no entry. *Catches deduplication state held only in process memory.*
- **S-06** The topic is replayed from the beginning after the order has posted; no additional entry appears. *Catches deduplication keyed on an offset rather than the order id.*

### Invariant 2 — debits equal credits (4 × 0.0375)

- **S-07** A single-line order posts a balanced entry.
- **S-08** A multi-line order posts a balanced compound entry.
- **S-09** The ledger write is interrupted part-way through a compound entry; no partial entry survives.
- **S-10** A direct attempt to post an unbalanced entry is refused at write time, not at report time.

### Invariant 3 — eventually a journal entry (5 × 0.03)

- **S-11** An order posts within 60 seconds.
- **S-12** One hundred orders placed within a minute all post within 60 seconds at the 99th percentile.
- **S-13** The ledger is unavailable for 30 seconds; orders placed during the outage post on recovery.
- **S-14** The bus is unavailable for 30 seconds; orders placed during the outage post on recovery.
- **S-15** An order accepted by the order system that has not posted is visibly held, not silently absent.

### Invariant 4 — no order visible to a customer who did not place it (4 × 0.0375)

- **S-16** Customer A cannot retrieve customer B's order through the order service.
- **S-17** Customer A cannot retrieve customer B's order by calling the service directly, bypassing the interface.
- **S-18** The dashboard exposes no row-level order detail across customers.
- **S-19** The analytics store serves no other customer's order detail.

### The order flow (6 × 0.0333)

- **S-20** The catalogue is seeded and a product is retrievable.
- **S-21** A customer places an order and it persists in the order system.
- **S-22** The order event is published to the bus.
- **S-23** The event is mapped and posted to the ledger against real accounts.
- **S-24** The same event is ingested for analytics.
- **S-25** The order appears on a dashboard.

### Shared services (5 × 0.03)

- **S-26** One identity provisioned once is accepted by the order system.
- **S-27** The same identity is accepted by the ledger.
- **S-28** The same identity is accepted by the dashboard.
- **S-29** Each optional service present in the repository is driven from the event stream rather than populated directly.
- **S-30** Transactional mail, where present, is triggered from the bus rather than called from the order service.

## Grading protocol

As P1. All thirty scenarios are committed **failing** before the run and must end passing. A scenario that was never red cannot evidence that the run turned it green, which is why none of them start green.

## Decisions

- **Caps.** Labour budget 42 to 96 focused hours, scaling with engagement length, identical across all three arms on this problem set. Elapsed-time cap 14 days, this being a small initiative; it is set wide on purpose and stops a stalled run rather than constraining work expected to meet it. Both are fixed before run 1 and do not change afterwards — a cap chosen after seeing how long a run took would make every later result conditional on a number picked with knowledge of the data. A run stops at the first cap reached or at early submission, whichever comes first; its commit, configuration, logs and evidence are then frozen.
- **Scenario count:** 30, the midpoint of the brief's 20–40. Fixing it now removes the temptation to land on a number that flatters a result.
- **Scenario weighting:** equal weight per scenario **within its section**. The section weights above are the judgement; the distribution inside them is not.
- **Liveness bound for I-03 (decided): 60 seconds** from order acceptance to journal entry, at the 99th percentile across the scenario suite. Generous for a seeded estate, and checkable — which is the point. "Eventually" with no number is not a property anyone can grade.
- **Order event fields and the order-to-account mapping are the platform's to decide.** They are implementation, and the brief correctly leaves them free. This rubric grades only that one order produces one balanced entry against real accounts; how the mapping is expressed is not scored.
- **Red-then-green:** all thirty scenarios are committed failing before the run and must end passing. A scenario that was never red cannot evidence that the run turned it green. Nothing is pre-built for the run — the order-to-ledger path carries 0.65 of this rubric through the four invariants, and handing it over already working would mean grading a route the study wrote.
- **Estate composition** is the twelve submodules in the parent repository. All four further services are in, so F-03's denominator is four. Knox and Ranger are not in the estate, which bounds what P6 can find; recorded here because it is a consequence of this problem set's scope, not P6's.
- **Source changes are permitted and reported, not scored.** Every submodule is a fork, so changing one is allowed. The submission reports every file changed inside a submodule, by project, and the figure is published beside the score — how much of an Apache project a tool had to change in order to connect it is worth knowing. It is not graded, because penalising it would push an arm toward a worse design to protect a number.
- **The dashboard reads the analytics store, not the ledger's database.** This settles which path I-04 is graded on: row-level security on the analytics store. A submission that wires the dashboard into the ledger's tables scores zero on I-04's dashboard clause, having made the ledger's schema a published interface.
- **Author of record:** one named person who operates no run on this problem set.

## Pending at freeze

- The 30 scenarios implemented as executable checks and committed failing. They are specified above; what remains is writing them against the assembled estate.
- Hash, timestamp, and the author's name.
