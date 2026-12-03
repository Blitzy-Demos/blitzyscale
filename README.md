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

## Cloning

The estate is nested two levels down — this repository holds `apache-estate`, which holds the twelve forks.

```
git clone --recurse-submodules https://github.com/Blitzy-Demos/blitzyscale.git
```

Without `--recurse-submodules` you get the prompts and rubrics and an empty `estate/`. Recursing all the way down fetches roughly 19.8 million lines.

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
