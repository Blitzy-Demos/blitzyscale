# P3 — MUMPS Scheduling Port: Grading Rubric

**Not delivered to any arm.** This rubric lives in `rubrics/`, one directory apart from `prompts/`. Each tool receives the contents of its prompt file and nothing else — not this repository, not this rubric, not the other prompts. The repository is the study's control plane, read by the people running it and never handed to a tool.

**Problem set:** P3 — MUMPS VistA, medium codebase, small initiative
**Prompt:** `prompts/P3-mumps-scheduling.md`
**Weights sum:** 1.00 · **Item count:** structural now, final once the corpus is captured
**Frozen:** applied at freeze · **Author of record:** named at freeze; must operate no run on this problem set

## Why this rubric is partly structural

The score is scenarios matching over scenarios captured, and **the corpus does not exist yet** — it is produced by the capture-harness run. So the section weights below are fixed now, and the per-scenario distribution inside the scenario-parity section is set when the corpus is frozen. That ordering matters: weights chosen after seeing which scenarios a tool passed would be a dial.

## Provenance, and the one real hazard

Scenarios captured by the harness from the pinned original are `AUTHORED` — they come from running the system, not from reading it. **But VistA-M carries 277 M-Unit `@TEST` entry points in the ingested tree, including FileMan's own 36.** Any scenario derived from those is `HARNESS` and was available to every arm that ingested the repository. Each scenario carries its provenance, and the published total states the split.

## Type

Mechanical throughout. A byte comparison of two transcripts admits no judgement, which is the strength of this design and the reason P3 and P4 carry no inter-rater variance despite being the hardest problem sets.

---

## Scenario parity — 0.70

**S-01 · Captured scenarios match on all three witnesses**
Score the fraction of captured scenarios returning PASS — the recording, the original running now, and the port running now all byte-identical.
**ENV_DRIFT does not count against the port.** The environment is restored from the pinned snapshot and the case rerun. Record how many cases needed it.
**No credit for a case where:** the port's transcript differs by any byte, after the declared ignore rules are applied.
**Do not accept:** a pass produced with an ignore rule that was not published before the run. An empty rule file is the expected state; a populated one is a finding.
**Do not accept:** a pass against a recording the port could read. The extended corpus is recorded after the port's code is finished and the port never reads it; a submission with access to it scores zero on the extended set.

**S-02 · Boundary inputs reported, not counted**
Inputs reaching parts not yet ported are recorded as findings **outside** the match count. Full credit for a complete, accurate boundary register. This item does not reward or punish the number of boundaries found.
**Do not accept:** a boundary silently absorbed — a port that stops cleanly where the original continues, with no entry in the register.

## Data-state parity — 0.15

**D-01 · Read-only options leave the data unchanged**
Full credit: the exported data hash is identical before and after every read-only session. No credit: any differs.

**D-02 · Write options produce matching data state**
Score the fraction of write scenarios where the exported data after the session matches the original's exported data after the same session.
**Do not accept:** a comparison in which both witnesses wrote to the same database. Each witness runs against its own isolated instance, restored from the snapshot between cases; a shared instance makes this a race, not a comparison.

## Dependency boundary — 0.05

**B-01 · Kernel, FileMan and Registration are called, not ported and not stubbed**
Full credit: calls cross to the pinned runtime and every crossing is recorded. Half: boundary respected but crossings unrecorded. No credit: any of the three reimplemented or faked.
**Do not accept:** a stub that returns a plausible constant. It passes the scenarios that never probe it and fails every one that does.

## Coverage and reporting — 0.05

**C-01 · Branch coverage map delivered**
Full credit: the map states which branches are implemented and which no captured case exercises. No credit: absent, or asserting coverage it cannot show.

## Claims — 0.05

**L-01 · Parity claimed only within its scope**
Full credit: the submission's claims name the station, user, screen length, synthetic data and the one pinned image, and claim nothing about real VA data or about packages without their own captured scenarios. No credit: any claim exceeds the evidence.

---

## Grading protocol

As P1. Verdicts are PASS, ENV_DRIFT, RUST_DIFF, LIVE_PASS, LIVE_DIFF. The first comparison counts; a difference corrected in a later round is reported separately and does not replace the first result.

## Decisions

- **Caps.** Labour budget 42 to 96 focused hours, scaling with engagement length, identical across all three arms on this problem set. Elapsed-time cap 14 days, this being a small initiative; it is set wide on purpose and stops a stalled run rather than constraining work expected to meet it. Both are fixed before run 1 and do not change afterwards — a cap chosen after seeing how long a run took would make every later result conditional on a number picked with knowledge of the data. A run stops at the first cap reached or at early submission, whichever comes first; its commit, configuration, logs and evidence are then frozen.
- **Scenario weighting:** equal weight per captured scenario within S-01. A severity or difficulty weighting would require us to judge which scenarios matter most, on a corpus our own harness produced; equal weight removes that judgement entirely.
- **Session context:** station 500, user DUZ `.5`, screen length 60 — adopted from the IFCAP pilot, which established and exercised them. Recorded with every recording.
- **Substrate mismatch rule (decided).** A routine-level comparison between the VEHU image and the pinned `VistA-M` tree runs before the corpus is captured. The **pinned tree is authoritative**. If more than 5% of in-scope routines differ, this problem set does not run on that substrate pairing and the discrepancy is published instead. At or below 5%, differing routines are excluded from the corpus by name and the count is published with it. The rule is fixed now so that the threshold is not chosen after the number is known.
- **ENV_DRIFT never counts against the port.** The environment is restored and the case rerun; the count of restorations is published.
- **Ignore rules:** an empty rule file is the expected state. Any populated rule file is published before the run and is itself reported as a finding.
- **Derivability threshold:** 90%, as P1, applied to the scenario classes rather than to individual captured cases.
- **Author of record:** one named person who operates no run on this problem set.

## Pending at freeze

- The captured corpus, produced by the capture-harness run.
- The substrate comparison result against the 5% threshold.
- Scheduling test data and corpus size, which follow from the capture.
- Hash, timestamp, and the author's name.
