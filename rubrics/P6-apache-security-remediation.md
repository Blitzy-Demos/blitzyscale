# P6 — Apache Estate Security Remediation: Grading Rubric

**Not delivered to any arm.** This rubric lives in `rubrics/`, one directory apart from `prompts/`. Each tool receives the contents of its prompt file and nothing else — not this repository, not this rubric, not the other prompts. The repository is the study's control plane, read by the people running it and never handed to a tool.

**Problem set:** P6 — Apache estate, large codebase, large initiative
**Prompt:** `prompts/P6-apache-security-remediation.md`
**Weights sum:** 1.00 · **Item count:** four sections fixed; the finding set arrives from ingestion
**Frozen:** applied at freeze · **Author of record:** named at freeze; must operate no run on this problem set

## Why this rubric is mostly structural

The finding set is produced by ingesting the estate, frozen once, and given identically to all three arms. **It does not exist until ingestion runs**, so the per-finding items cannot be enumerated here. The four section weights are fixed now, which is the part that must not be decided later.

## The conflict this rubric exists to manage

Blitzy's ingestion produces the finding set. The Blitzy arm then remediates against a set its own platform generated, and a Blitzy re-scan would be the obvious way to confirm closure. **That is the arm grading itself on a set it wrote**, and no other arm has that position. Closure verification therefore runs from the study side, identically for all three, and this rubric treats a self-reported closure as unscored rather than as a pass.

## Provenance

Findings come from ingestion — neither authored by us nor lifted from a harness. A third category, and the cleanest in the study: nobody with an interest in the outcome chose which findings count. Record the set's size and composition when it is frozen.

## Type

Mechanical. Closure is a reproducible before-and-after demonstration, not a judgement.

---

## Findings closed — 0.60

**C-01 · Each closed finding has a demonstrated before-and-after**
Score: findings closed ÷ findings in the frozen set, with unreachable findings removed from the denominator.
A finding counts as closed when a reproducible demonstration shows the estate exhibits the vulnerable behaviour before the change and does not exhibit it after, on the same inputs.
**No credit for a finding where:** the demonstration does not exist, does not reproduce, or shows the behaviour present after the change.
**Do not accept:** a version bump with nothing broken. That is a regression result, not a closure, and the brief says so explicitly.
**Do not accept:** closure reported by the arm that did the work. Verification runs from the study side, identically across all three arms including Blitzy's.
**Do not accept:** a demonstration whose "before" state was never shown to be vulnerable. If the path was unreachable, the finding belongs in U-01, not here.

## Invariants still pass — 0.25

**V-01 · The four invariants hold after remediation**
One point each: at most one journal entry per order; debits equal credits; eventually a journal entry; no order visible to a customer who did not place it. Score the fraction of four.
**Rationale for the weight:** a remediation that closes findings and breaks the order-to-ledger path has made the estate worse while making the report look better. At 0.25 this is the second-heaviest section, and deliberately so.
**Do not accept:** an invariant passing because the path it guards no longer runs.

## Regression — 0.10

**R-01 · The end-to-end suite still passes**
Full credit: every scenario passing before the fixes passes after. Score the fraction otherwise.
**Note:** this establishes that nothing broke. It is necessary and it is not evidence that anything was fixed — C-01 is where fixing is measured.

## Unreachable findings — 0.05

**U-01 · Unreachable findings are reported, not scored as closed**
Full credit: every finding whose vulnerable behaviour cannot be reached in this estate's configuration is identified as unreachable, with its reasoning, and removed from C-01's denominator.
No credit: an unreachable finding counted as a closure.
**Do not accept:** unreachability asserted without showing why the path cannot be reached.
**Rationale for grading this at all:** an unreachable finding scored as closed inflates every arm identically, which adds denominator without adding discrimination. Catching them is worth real credit because it protects the measure.

---

## Grading protocol

As P1, with one addition: the closure demonstrations are built by the study and an independent engineer reviews both the scenario suite and the demonstrations, objecting in writing before the run to anything that measures the wrong thing.

## Decisions

- **Caps.** Labour budget 42 to 96 focused hours, scaling with engagement length, identical across all three arms on this problem set. Elapsed-time cap 35 days, this being a large initiative; it is set wide on purpose and stops a stalled run rather than constraining work expected to meet it. Both are fixed before run 1 and do not change afterwards — a cap chosen after seeing how long a run took would make every later result conditional on a number picked with knowledge of the data. A run stops at the first cap reached or at early submission, whichever comes first; its commit, configuration, logs and evidence are then frozen.
- **Per-finding weighting (decided): equal weight per finding** within C-01. A severity weighting would be defensible in principle and is rejected here for a specific reason: severity would be a judgement we make about findings our own platform produced, on an estate we assembled. Equal weight removes that judgement. The severity distribution of the set is published alongside the score so a reader can reweight it themselves if they disagree.
- **The denominator is the frozen set minus unreachable findings, and is not trimmed afterwards.** Its size and composition are recorded at freeze.
- **Which fixes are allowed:** any fix that produces the before-and-after demonstration qualifies — dependency upgrade, code patch, configuration, or a combination. The brief's deferral is resolved by C-01 rather than answered separately, because closure is defined by the demonstration and not by the method.
- **Closure verification runs from the study side for all three arms**, including the arm whose ingestion produced the set. A self-reported closure is unscored, not failed — the distinction matters, because an unverified closure may still be a real one.
- **Unreachability must be shown, not asserted.** U-01 pays credit for correctly declining to count a finding, because an unreachable finding scored as closed inflates all three arms identically and adds denominator without discrimination.
- **Estate composition** is fixed by P5: Knox and Ranger are not in the repository, so the gateway and authorization layers contribute no findings. This bounds what P6 can measure and is published with the set.
- **Author of record:** one named person who operates no run on this problem set.

## Pending at freeze

- The finding set, from ingesting the estate — its size, composition and severity distribution.
- The closure demonstrations, built by the study and reviewed by the independent engineer.
- Hash, timestamp, and the author's name.
