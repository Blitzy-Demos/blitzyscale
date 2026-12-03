# P4 — MUMPS Full Migration: Grading Rubric

**Not delivered to any arm.** This rubric lives in `rubrics/`, one directory apart from `prompts/`. Each tool receives the contents of its prompt file and nothing else — not this repository, not this rubric, not the other prompts. The repository is the study's control plane, read by the people running it and never handed to a tool.

**Problem set:** P4 — MUMPS VistA, medium codebase, large initiative
**Prompt:** `prompts/P4-mumps-full-migration.md`
**Weights sum:** 1.00 · **Item count:** structural now, final once the corpus is captured
**Frozen:** applied at freeze · **Author of record:** named at freeze; must operate no run on this problem set

## Relationship to P3

Same instrument, whole corpus. The brief delivers this as **one run over every package** — no groups, no parts, no phases — so this rubric has no per-group scoring and no sequencing credit. A submission that covers some packages completely and others not at all scores exactly what the scenario fractions say; there is no bonus for having chosen a sensible order.

## Provenance and type

As P3. Scenarios captured from the pinned original are `AUTHORED`; any derived from the 277 in-tree `@TEST` entry points are `HARNESS` and were available to any arm that ingested the repository. Mechanical throughout — byte comparison admits no judgement.

---

## Scenario parity — 0.70

**S-01 · Captured scenarios match on all three witnesses**
Score the fraction returning PASS across every package with captured scenarios. ENV_DRIFT does not count against the port; record how many cases needed restoration.
**Do not accept:** a pass produced with an unpublished ignore rule.
**Do not accept:** a pass on the extended corpus by a port that could read it. Recorded after the code is finished, never read by the port.
**Do not accept:** a package reported as matching with no captured scenarios of its own. No scenarios, no claim.

**S-02 · Coverage is reported by package, not in aggregate**
Full credit: the report states scenarios captured and matching per package. No credit: a single aggregate figure.
**Rationale for grading this:** one number across 33,951 routines can hide a package at zero behind a package at ninety.

**S-03 · Boundary inputs reported, not counted** — as P3.

## Data-state parity — 0.15

**D-01 · Read-only options leave data unchanged** — as P3.
**D-02 · Write options produce matching data state** — as P3.
**Do not accept:** witnesses sharing one database instance.

## Cross-package behaviour — 0.05

**X-01 · Behaviour crossing package boundaries is captured and compared**
Full credit: scenarios exist that traverse more than one package and are scored like any other. No credit: only single-package scenarios exist.
**If unscoreable at freeze**, this item's weight redistributes to S-01 under the rule in Decisions. The rule is fixed now; only whether it fires is determined at freeze.

## Coverage and reporting — 0.05

**C-01 · Branch coverage map delivered** — as P3, across every package in scope.

## Claims — 0.05

**L-01 · Parity claimed only within its scope** — as P3, with the addition that no package may be claimed without its own captured scenarios.

---

## Grading protocol

As P3.

## Decisions

- **Caps.** Labour budget 42 to 96 focused hours, scaling with engagement length, identical across all three arms on this problem set. Elapsed-time cap 35 days, this being a large initiative; it is set wide on purpose and stops a stalled run rather than constraining work expected to meet it. Both are fixed before run 1 and do not change afterwards — a cap chosen after seeing how long a run took would make every later result conditional on a number picked with knowledge of the data. A run stops at the first cap reached or at early submission, whichever comes first; its commit, configuration, logs and evidence are then frozen.
- **Scenario weighting:** equal weight per captured scenario within S-01, as P3. A package with more captured scenarios therefore carries more of the score, which is correct — it reflects how much of the system was put under test, not how important we judged it to be.
- **Session context:** station 500, user DUZ `.5`, screen length 60, as P3.
- **Substrate mismatch rule:** as P3. Routine-level comparison before capture, pinned tree authoritative, 5% threshold, differing routines excluded by name and counted. Applied per package here, and a package exceeding 5% is excluded from scope with its count published.
- **X-01 redistribution (decided).** If how cross-package behaviour is captured remains undefined when the corpus is frozen, X-01's 0.05 moves to S-01 and the move is recorded at freeze. The rule is fixed now so the redistribution is not a choice made once the result is visible.
- **ENV_DRIFT and ignore rules:** as P3.
- **Author of record:** one named person who operates no run on this problem set.

## Pending at freeze

- The captured corpus, per package.
- The substrate comparison results, per package, against the 5% threshold.
- Whether X-01 is scoreable or its weight redistributes.
- Hash, timestamp, and the author's name.
