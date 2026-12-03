# Apache Estate 2b Security Remediation: Business Requirements

## Goal
- [ ] Close security findings across several Apache estate services at once. Not every finding carries a published CVE.
- [ ] Every end-to-end scenario still passes after the fixes.
- [ ] Each fix is made with knowledge of what it affects in the other services.

## Before the run
- [ ] The integration layer from 2a exists and the estate runs end to end. Without it, there is nothing for "the estate still works" to be true or false about.
- [ ] The estate is frozen and published.
- [ ] The end-to-end scenario suite is committed. It is built by us, never by an arm.
- [ ] An independent engineer reads the suite and the closure demonstrations, and objects in writing to anything that measures the wrong thing.

## The estate
- [ ] The estate is already assembled: one parent repository with each Apache project included as a submodule. The repository defines the estate.
- [ ] Core services: OFBiz, Kafka, Fineract, Camel, Syncope, Druid, Superset.
- [ ] Also in scope: Solr, James, Unomi, Guacamole. All four are present in the repository and all four contribute findings.
- [ ] Knox and Ranger are not in the estate.

## The advisory set
- [ ] The set is the security findings produced by ingesting the estate. It is not curated by hand and no advisory is chosen for its shape.
- [ ] The set is frozen once, before any run, and the identical set is given to all three arms. No arm selects, filters, or extends its own set.
- [ ] Taking the set from ingestion rather than hand-picking it removes the selection question entirely: nobody with an interest in the outcome decides which findings count.
- [ ] The set is whatever ingestion finds across the estate, however large. The denominator is not trimmed to make completion rates look better.
- [ ] The estate's composition determines the set. A service that is not in the estate contributes no findings, so the repository's contents fix the exposure available here.
- [ ] A finding whose vulnerable behaviour cannot be reached in this estate's configuration is reported as unreachable and removed from the denominator. It is not scored as closed. Establishing unreachability is a publishable result but it is not remediation.

## How success is measured
- [ ] The score is findings closed over findings in the frozen set, with unreachable findings removed from the denominator.
- [ ] **Closed means demonstrated, not asserted.** For each finding there is a reproducible demonstration that the estate exhibits the vulnerable behaviour before the change and does not exhibit it after, on the same inputs. A version bump with nothing broken is not a closure.
- [ ] **Closure is verified by the study, never by the arm that did the work.** The same verification runs against all three arms, including the Blitzy arm, whose own ingestion produced the set. An arm does not report its own findings closed.
- [ ] The end-to-end suite is the regression check: every scenario passes before the fixes and still passes after them. This establishes that nothing broke, which is necessary and is not the same as a fix.
- [ ] The four invariants still pass after remediation: at most one journal entry per order, debits equal credits, eventually a journal entry, and no order visible to a customer who did not place it.
- [ ] The demo shows the estate still running after the patch.

## Done when
- [ ] The run has stopped at its cap or submitted, every finding it closed has its before-and-after demonstration, and every end-to-end scenario still passes.
- [ ] Partial completion is a result, not a failure. The score is the percentage of the frozen set closed, and an arm that closes some of it has produced a measurement.
