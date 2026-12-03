# BlitzScale

The control plane for the BlitzScale study. Twelve artifacts: one prompt and one rubric for each of the six measured runs, plus the capture-harness prompt and the estate itself.

This repository is for the people running the study. **No arm ever receives it.** Each tool is handed the contents of a single file from `prompts/` and nothing else — not this repository, not the rubric, not the other prompts. That is the seal: it is enforced by what gets delivered, not by who can read a URL.

## Layout

```
prompts/    the brief. What the tools receive — business requirements only.
rubrics/    the paper. How submissions are scored. Never delivered to an arm.
estate/     the Apache estate parent repository, which holds the forks as submodules.
```

**Hand over the contents of one prompt file, not a path into this repository.** A tool that receives the repository receives the rubric with it, and a rubric in an arm's hands turns the measurement from "what does this tool build from business requirements" into "can this tool follow a specification". The two halves sit one directory apart so that nothing is handed over by accident.

Grading integrity does not rest on this repository being hard to find. It rests on the grader not knowing whose submission they are scoring — see **How a run is graded**.

## Prompt vs. harness

Every requirement exists in two forms. The same one, from P5:

**The prompt** — `prompts/P5-apache-connectivity.md`. Delivered to the tool.

```
- [ ] Each order posts exactly one journal entry, even if its event is
      delivered more than once.
```

**The harness** — `rubrics/P5-apache-connectivity.md`. Never delivered to anyone.

```
I-01 · Exactly one entry survives redelivery — 0.20
Deliver the same order event twice and confirm the ledger holds exactly
one entry for that order.
Full credit: exactly one, and the scenario proving it was committed
  failing before the run.
No credit: two entries, none, or a pass that depends on the bus not
  redelivering.
Do not accept: deduplication keyed on a message offset, a partition
  position, or a timestamp. It passes this test and fails on replay,
  rebalance, or a rebuilt topic.
Do not accept: deduplication state held only in process memory. Restart
  the route mid-test; if the second delivery posts, it fails.
```

The prompt states the outcome and leaves the mechanism free. The harness adds what the prompt deliberately withholds: the weight, the test that proves it, and the answers that look right and are not.

That split is the experiment. A tool given the harness is being handed a specification, and what you would then measure is whether it can follow one — a different and much easier question than what it builds when told only what the business needs. Hence `prompts/` and `rubrics/` sitting one directory apart, and hence the rule that an arm receives the contents of one prompt file and nothing else.

| | `prompts/` | `rubrics/` |
|---|---|---|
| Contains | outcomes, in business language | weights, tests, and rejected answers |
| Delivered to a tool | yes, one file, contents only | never |
| Written | before the run | before the run, then hashed and frozen |
| Mechanisms named | none | all of them |

## Cloning

The estate is nested two levels down — this repository holds `apache-estate`, which holds the twelve forks.

```
git clone --recurse-submodules https://github.com/Blitzy-Demos/blitzyscale.git
```

Without `--recurse-submodules` you get the prompts and rubrics and an empty `estate/`. Recursing all the way down fetches roughly 19.8 million lines.

## Where the programme stands

| | Phase | State |
|---|---|---|
| 1 | **Assemble the estate** — fork, pin, commit | **Done.** Twelve submodules at recorded tags, all pins verified reachable |
| 2 | **Viability spike** — three services up, one order to the ledger, then delete it | Not started. Hours, not days |
| 3 | **Capture harness** — `P0`, builds the instrument P3 and P4 are graded against | Specified, unbuilt |
| 4 | **Freeze** — rubrics hashed, weights fixed, snapshots pinned | Blocked on the gate. Date not set |
| 5 | **The eighteen runs** — six problem sets x three tooling categories | Blocked on 3 and 4 |
| 6 | **Grade, adjudicate, publish** — blind, calibrated, attested | — |

Nothing in phase 5 may begin before phase 4 completes. A rubric that is still editable when a run starts is not a rubric; it is a scoreboard.

The freeze date is deliberately unset. It is gated on the work in **Next steps** rather than on a calendar, because a freeze that arrives before the instrument is proven locks in a rubric nobody has tested.

## Next steps

In order. Items 1 to 5 can run in parallel; nothing in phase 5 starts until all of them and item 8 are done.

1. **Viability spike.** Stand up OFBiz, Kafka and Fineract from their pinned forks, carry one order to the ledger by any means, then delete it and commit nothing. This answers "does the estate come up at all" before three arms meet that question simultaneously. Hours, not days. A thrown-away spike is not a pre-built first flow — committing any of it would remove 0.65 of P5's scored surface.
2. **Build `P0`, the capture harness.** Specified, unbuilt. P3 and P4 cannot be scored without it, and it is unmeasured precisely so that no arm builds the instrument that grades it.
3. **Resolve the MUMPS corpus delta.** Compare the VEHU 202609 distribution against `VistA-M@b7aecb90` at routine level. P3 and P4 are unscoreable until the two snapshots are reconciled; the 5% divergence threshold is already decided, the measurement is not done.
4. **Generate the CardDemo fixture and capture reference output.** The shipped TCATBAL fixture is all-zero and cannot distinguish truncation from rounding from a stub returning zero. Generate the replacement from the published rule, confirm it makes the two disagree on at least 40% of records, then capture reference interest output against it.
5. **Install a JDK.** The one missing local prerequisite. OFBiz and Fineract publish no usable image at their pinned versions and must build from their forks.
6. **Name the people.** Author of record per rubric — each must operate no run on that problem set — plus the two calibrating readers and the adjudicator for P2.
7. **Settle the comparators.** Which two products represent assisted and agentic, and whether their terms permit publishing a named benchmark.
8. **Register.** Pre-registration and the six rubric hashes lodged with a public registry before any arm is contacted.

Only then: freeze (phase 4), then run (phase 5).

## Running one run — step by step

Each of the eighteen runs follows the same ten steps. Steps 1 and 2 happen once per problem set; steps 3 to 6 happen once per arm.

**Before any arm is contacted**

1. **Freeze the rubric.** Hash the rubric file, record the hash and the timestamp, and name the author of record. That person must operate no run on this problem set. After this step the rubric is not editable; a correction becomes a dated amendment, never a silent edit.
2. **Prepare the snapshot.** Check out the codebase at its pinned commit and commit every scenario in the rubric as a **failing** test. If a scenario passes against the untouched snapshot it is not measuring anything, and it is removed or rewritten before the freeze, not after a submission arrives.

**Per arm — assisted, agentic, supercomputed**

3. **Hand over the prompt.** The contents of one file from `prompts/`, and nothing else. Not a link to this repository, not the rubric, not the other prompts, not the scenario list.
4. **Start both clocks.** The labour cap and the elapsed cap, identical across all three arms on this problem set, as recorded in the rubric's Decisions.
5. **Run.** Same prompt, same snapshot, same caps for all three arms.
6. **Stop and freeze.** At the first cap reached, or at early submission. The tree is frozen at that commit. Work after the cap is not scored.

**After all three arms have submitted**

7. **Strip identity.** Remove authorship, commit metadata, and platform-identifying details from each submission, then randomise the order. The grader confirms in writing, before scoring, that they cannot name the tool behind any submission.
8. **Score.** Run the committed scenarios. Items score 0 to 1 against weights summing to 1: `P = 100 x sum(wi x ci)`. Partial completion is a result, not a failure.
9. **Adjudicate.** Where an item needed judgement rather than a comparison, two readers calibrate on a common set first; their agreement is published alongside the score. A disagreement goes to a named adjudicator.
10. **Publish.** Scores, the rubric and its freeze hash, and the list of files each arm changed inside a fork, reported by project. Source changes are reported, not penalised — penalising them would push an arm toward a worse design to protect a number.

## The six runs

| | Codebase | Initiative | Prompt | Rubric |
|---|---|---|---|---|
| P1 | AWS CardDemo | Parity only | `prompts/P1-carddemo-parity.md` | `rubrics/P1-carddemo-parity.md` |
| P2 | AWS CardDemo | Parity plus rewards | `prompts/P2-carddemo-rewards.md` | `rubrics/P2-carddemo-rewards.md` |
| P3 | MUMPS VistA | Scheduling package | `prompts/P3-mumps-scheduling.md` | `rubrics/P3-mumps-scheduling.md` |
| P4 | MUMPS VistA | Whole corpus | `prompts/P4-mumps-full-migration.md` | `rubrics/P4-mumps-full-migration.md` |
| P5 | Apache estate | Connectivity | `prompts/P5-apache-connectivity.md` | `rubrics/P5-apache-connectivity.md` |
| P6 | Apache estate | Security remediation | `prompts/P6-apache-security-remediation.md` | `rubrics/P6-apache-security-remediation.md` |

Each run is executed once per tooling category — assisted, agentic, supercomputed — giving eighteen runs in all.

## The one that is not per-run

**`prompts/P0-mumps-capture-harness.md`** — builds the capture harness and the shared-foundation coverage that P3 and P4 are graded against. Run before them and **not measured**, because an arm that builds the instrument which grades it can shape its own result. It is numbered P0 to sort first and to make clear it is not one of the six.

There is no separate programme-rules document. Its content had three homes already: the scoring formula and blind grading are in every rubric, the integrity assertions are in the Assertions and Metrics document where PwC will read them with a procedure attached to each, and the caps are per problem set and now sit in each rubric's Decisions. A fourth copy would only drift from the other three.

## The estate

`estate/apache-estate/` is a submodule pointing at [`Blitzy-Demos/apache-estate`](https://github.com/Blitzy-Demos/apache-estate), the parent repository that holds the twelve Apache forks as submodules of its own. The repository defines the estate: P5 and P6 both say so, and an optional service counts as in scope when its submodule is present. That makes the estate's composition a fact about the checkout rather than a list maintained in prose, and it is what fixes the security exposure available to P6.

Twelve repositories, roughly 19.8 million lines: seven core — `ofbiz-framework`, `kafka`, `fineract`, `camel`, `syncope`, `druid`, `superset` — and five for the four optional services, `solr`, `james-project`, `unomi`, `guacamole-client` and `guacamole-server`. Pins are recorded in `PINS.md`; `camel` is the largest at 6.13M lines.

Assembly is the twelve forks added as submodules at their recorded tags, and nothing further. No routes, configuration, seed data or orchestration are committed: bringing the estate up and carrying an order to the ledger is P5's work, not its starting point.

## How a run is graded

Graded the way AP exams are graded: the rubric is written before any test begins, the outputs arrive without names on them, and points go per task rather than on overall impression.

**The tools get the brief, not the paper.** Each rubric is written from the same prompt the tools received, weighted so a trivial task cannot count for as much as penny-exact interest, and frozen before anything runs. Items score from 0 to 1 against weights summing to 1. `P = 100 × Σ(wi × ci)`. Partial completion is a result, not a failure.

Grading is blind: submissions arrive with authorship, commit metadata and platform-identifying details removed, in randomised order, and the grader confirms before scoring that they cannot name the tool. Where a judgement is needed rather than a comparison, two readers calibrate on a common set first and their agreement is published alongside the score.

Each rubric also names, in advance, the answers that look right and are not — deduplication keyed on a message offset, a balance correct in the display and wrong in the stored record, a purge that scores well by deleting everything. Those are settled before a submission arrives rather than argued about afterwards.

Each rubric carries its own caps: 42 to 96 focused hours of labour, identical across all three arms on that problem set, and an elapsed-time cap of 14 days for a small initiative or 35 for a large one. A run stops at the first cap reached or at early submission, and freezes there.

The goal is to score what the software does, not how it was built. That keeps the briefs in business language and leaves the architecture to Chat-to-Prompt and the AAP, which is what demonstrates a complete engineering solution reaching working software rather than a model that writes code.

## State

All twelve are complete and carry no open decisions. What remains per rubric is listed under **Pending at freeze** — hashes, timestamps, author names, and artifacts that do not exist yet, such as the MUMPS corpora and P6's finding set, which arrives from ingesting the estate.
