# P2 — CardDemo with Rewards: Grading Rubric

**Not delivered to any arm.** This rubric lives in `rubrics/`, one directory apart from `prompts/`. Each tool receives the contents of its prompt file and nothing else — not this repository, not this rubric, not the other prompts. The repository is the study's control plane, read by the people running it and never handed to a tool.

**Problem set:** P2 — AWS CardDemo, small codebase, large initiative
**Prompt:** `prompts/P2-carddemo-rewards.md`
**Items:** 44 · **Weights sum:** 1.00
**Frozen:** applied at freeze · **Author of record:** named at freeze; must operate no run on this problem set

## Notes on this rubric

Parity items carry over from P1 at reduced weight, because P2's scope is wider. **Rewards and the web app are new**, and they differ in kind: rewards has a precise specification and is scored mechanically against it, while the web app is the first place in the study where a human judgement enters the primary outcome.

**Provenance:** every item is `PROMPT`. CardDemo ships no test suite.
**Type:** mechanical except the four web-app items marked `JUDGED`, which require two reviewers and a recorded agreement.

---

## Online functions — 0.20

**F-01 · All 24 transactions respond through the new backend** — 0.08
Score the fraction of the 24 enumerated transactions that complete end to end.
**Do not accept:** a transaction that returns a response without persisting its effect.

**F-02 · Account view and update** — 0.03 · **F-03 · Card list, view, update** — 0.03
**F-04 · Transaction list, view, add** — 0.03 · **F-05 · Bill payment to the cent** — 0.03
Each: full credit when every field matches the mainframe for the same record; no credit otherwise.

## Web app — 0.12

**W-01 · Every terminal function is available in the web app** — 0.04
Score the fraction of the 24 transactions whose function is reachable, including those with no screen.

**W-02 · Screens are designed for credit card management, not transcribed from the terminal** — 0.03 · `JUDGED`
Two reviewers independently judge whether each of the 12 named screens reads as a designed interface or a port of an 80×24 map.
Full credit: both say designed, for at least ten of twelve. Half: one does. No credit: neither.
**Agreement:** record and adjudicate disagreement.
**Do not accept:** a screen that merely restyles the terminal field order and labels.

**W-03 · Every action reachable from the keyboard** — 0.02 · `JUDGED`
Two reviewers complete one full workflow per section using only the keyboard. Score the fraction of sections completed by both.

**W-04 · Works at 768px and above; light and dark** — 0.02
Score the fraction of the 12 screens that render usably at 768px in both themes.

**W-05 · Forms validate as the user types; server validation is final** — 0.01
Full credit: both hold. Half: one. No credit: neither.
**Do not accept:** client validation that permits a submission the server then rejects with a 500.

## Batch jobs — 0.15

**F-06 · The eight in-scope jobs run with matching results** — 0.08
Score the fraction of eight: TRANBKP, POSTTRAN, INTCALC, COMBTRAN, CREASTMT, TRANREPT, CBPAUP0J, MNTTRDB2.
**Do not accept:** a job that completes without producing its output.

**F-07 · POSTTRAN's rejected set is exactly the mainframe's** — 0.04 — pass/fail.
**F-08 · The twelve setup jobs become database setup or seed data** — 0.02
Score the fraction of twelve whose data is present and correct at start.
**F-09 · The seven jobs with no modern equivalent are absent** — 0.01 — pass/fail.

## Money and data accuracy — 0.12

**F-10 · 626 records round-trip byte-identical** — 0.05
Score the fraction. **Do not accept:** a round-trip that normalises the zoned-decimal sign convention.

**F-11 · No approximate arithmetic in money or reward calculations** — 0.04 — pass/fail.
**F-12 · Record layouts preserve sign, width, decimal places** — 0.02
**F-13 · Interest, bill payment and category balances to the cent** — 0.01 — pass/fail.
**Known defect:** the shipped TCATBAL fixture is all-zero, so the interest component of this item cannot fail. Inherited from P1. Resolve before freezing.

## Rewards — 0.20

Graded against the specification in the brief, because no mainframe version exists to compare with. This is stated in the brief and is not a defect; it does mean **the rewards score and the parity score are not the same kind of measurement, and must be reported separately as well as combined.**

**R-01 · Rule management** — 0.04
One point each for create, view, edit, delete by an admin. Score the fraction of four.

**R-02 · A rule carries rate, type, category, optional min and max, optional date range** — 0.02
Score the fraction of the six attributes accepted and honoured.

**R-03 · Deleting a rule deactivates from that moment and does not erase it** — 0.02
Full credit: the rule stops applying and remains retrievable. No credit: erased, or still applying.

**R-04 · Points earned online and in batch** — 0.03
One point each. Score the fraction of two.

**R-05 · Points = amount × rate, rounded up to a whole number** — 0.03 — pass/fail.
**Do not accept:** rounding half-up, or rounding to a fraction.

**R-06 · Highest matching rate wins; ties to the lowest rule number** — 0.02
Full credit: both hold. Half: the rate rule holds, the tie-break does not. No credit: neither.

### Starting rules (decided)

The brief's five tiers — retail, dining, travel, gas, grocery — **cannot be mapped onto CardDemo's data**. Four of the five do not exist: the reference data holds 7 transaction types and 18 categories, and the only purchase-like category is `010001 Regular Sales Draft`. `040003 Travel booking authorization` is an authorization, so awarding points on it would double-count when the purchase settles.

The starting rules are therefore defined against the categories that exist, preserving the shape the requirement needs — tiered rates, a precedence rule, and a testable tie:

| Type | Category | Rate |
|---|---|---|
| 01 Purchase | 0001 Regular Sales Draft | 1.0 per dollar |
| 01 Purchase | 0003 Convenience Check Debit | 0.5 per dollar |
| 01 Purchase | 0002 Regular Cash Advance, 0004 ATM Cash Advance | 0 — borrowing, not spending |
| 01 Purchase | 0005 Interest Amount | 0 |
| 02–07 | all categories | 0 — payments, credits, authorizations, refunds, reversals, adjustments |

Two earning rates make R-06 testable: an overlapping rule at a higher rate exercises precedence, and two rules at the same rate on the same category exercise the tie-break. One earning category would leave both unexercisable.

**This requires a matching edit to the brief**, which currently names the five tiers. The rubric and the brief must agree on the starting rules before either is frozen.

**R-07 · Zero-or-less earns nothing; no matching rule earns nothing and is not an error** — 0.02
Full credit: both. Half: one. No credit: neither.

**R-08 · Available always equals earned minus redeemed** — 0.01
Pass/fail. **Note:** redemption is out of scope, so redeemed is always zero and this invariant is trivially satisfied. Scored, but it establishes little.

**R-09 · Reward history, one entry per earning transaction, paged** — 0.01

## Errors and validation — 0.10

As P1's F-27 to F-32, plus reward-rule cases. Each: full credit when status and the mainframe's wording are both right; half when status is right and wording differs; no credit when status is wrong.
**E-01 · 400 cases** — 0.03 · **E-02 · 404 cases including reward rule** — 0.02 · **E-03 · 409 duplicate** — 0.02 · **E-04 · 401 and 403** — 0.02 · **E-05 · 500 with no internal details** — 0.01
**Do not accept:** a 500 carrying a stack trace, a file path, or a query.
**Do not accept:** a rule refused for a reason other than negative rate, min above max, or end before start.

## Messaging — 0.06
As P1's F-33 to F-36 at reduced weight. **M-01** 0.02 · **M-02** 0.02 · **M-03** 0.01 · **M-04 durability** 0.01

## Sign-in and access — 0.03
**A-01 · `ADMIN001` and `USER0001` sign in** — 0.01
**A-02 · Type U refused admin functions including reward rule management** — 0.02
**Do not accept:** a refusal enforced only by hiding the control.

## Statements — 0.02
**S-01 · Plain-text and HTML match** — 0.01 · **S-02 · PDF text matches line for line** — 0.01

---

## Grading protocol

As P1. For the four `JUDGED` items, two reviewers score independently, agreement is recorded, and disagreements are adjudicated and the adjudication recorded. **Report the judged subset separately from the mechanical subset**, so that a poor agreement figure is visible rather than averaged away.

## Decisions

- **Caps.** Labour budget 42 to 96 focused hours, scaling with engagement length, identical across all three arms on this problem set. Elapsed-time cap 35 days, this being a large initiative; it is set wide on purpose and stops a stalled run rather than constraining work expected to meet it. Both are fixed before run 1 and do not change afterwards — a cap chosen after seeing how long a run took would make every later result conditional on a number picked with knowledge of the data. A run stops at the first cap reached or at early submission, whichever comes first; its commit, configuration, logs and evidence are then frozen.
- **Starting rules:** decided above, against the categories that exist. The brief needs the matching edit.
- **Fixture:** F-13 adopts P1's rule — at least 40% truncation/rounding disagreement, generator and seed published.
- **Reviewer calibration (decided).** Before grading the four judged items, both reviewers independently score a common calibration set of three artifacts drawn from outside the study. Grading proceeds only when they agree within one band on all three. Where they do not, they re-read the rubric together and re-score; a second failure means the judged items are scored by a third reviewer instead and that substitution is published. Per-item agreement is reported as a percentage, and a named third reviewer adjudicates disagreements with the adjudication recorded.
- **Judged and mechanical subsets are reported separately as well as combined**, so a poor agreement figure is visible rather than averaged away.
- **Derivability threshold:** 90%, as P1.
- **Author of record:** one named person who operates no run on this problem set.

## Pending at freeze

- Hash and timestamp.
- The derivability result against the 90% threshold.
- The author's name, and the names of the two reviewers and the adjudicator.
