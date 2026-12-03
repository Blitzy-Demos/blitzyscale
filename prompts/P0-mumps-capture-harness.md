# MUMPS 0 Capture Harness: Business Requirements

## Goal
- [ ] Build the harness that proves a MUMPS-to-Rust port prints what the original prints, and the coverage of the shared foundations it has to drive.
- [ ] This run is not measured. It produces the instrument the measured runs are graded against, so it is built before 1a and 1b and never by an arm.
- [ ] The IFCAP pilot is the working reference: the IFCAP option PRCH DISPLAY PO, entry point `EN3^PRCHRPT`, ported as a Rust crate and compared against the original on the VEHU test image. The harness generalises that pilot; it does not reinvent it.

## Why this is a separate run
- [ ] An arm that builds the tool which grades it can shape its own oracle. The measured runs must not list the replay suite, the comparison tool or the coverage map among their own deliverables, which is the rule the Apache side already follows: the suite is built by us, never by an arm.
- [ ] The IFCAP pilot proved the method on one read-only inquiry. Nothing has yet proved it on an option that changes data, and most of VistA changes data.

## The reference world
- [ ] Every comparison runs against one pinned test image, identified by its image digest, with the same loaded data every time.
- [ ] The image digest, the snapshot name and hashes of the loaded data are stored beside every recording. The IFCAP pilot's digest and export hash are the pattern.
- [ ] A database export is taken before and after every recorded run. For a read-only option the two hashes are identical, which is what proves the session changed nothing.
- [ ] **The image and the port's source must be shown to be the same software.** The pilot grades against a VEHU image while 1a and 1b port from a VistA-M tree. Before either measured run is scoped, compare the in-scope routines between the two and report the result. Where they differ, the pinned tree is authoritative and the difference is logged.

## The VistA process environment
- [ ] The harness establishes the process environment the Kernel sets at signon before calling anything. Without it, routines that reference `U` fail on an undefined local variable — which is a missing precondition in the harness, not a defect in the routines.
- [ ] The process date is pinned, never read from the clock. A routine that reads the process date must return the same value on every capture or the corpus is not reproducible.
- [ ] The session context is fixed and recorded with every case: station, user and screen length. The IFCAP pilot used station 500, user DUZ `.5`, screen length 60.

## Options that change data
- [ ] The harness supports options that change data, not only inquiries. This is the capability the pilot did not exercise and the reason this run exists.
- [ ] **Each witness runs against its own isolated instance.** Two witnesses writing through the same data layer to the same globals is a race, not a comparison. "The same loaded data every time" is a statement about the starting state and is not sufficient on its own.
- [ ] State is restored from the pinned snapshot before every case, so a case never sees what the previous case wrote.
- [ ] For an option that changes data, the exported data after the session must match the original's exported data after the same session, compared the same way as the printed output.

## How a comparison works
- [ ] A session is a list of lines typed at the prompts. Every witness receives the identical list.
- [ ] The complete printed output is compared as bytes, with one hash per witness. Nobody judges by eye.
- [ ] **Three witnesses must agree before a case passes:** the recording of the original, the original running now, and the port running now. Three witnesses rather than two is what separates a port defect from a changed environment.
- [ ] Verdicts are PASS (all three equal), ENV_DRIFT (the live original no longer matches its own recording, so the environment is restored and the case rerun), RUST_DIFF (the live original matches the recording and the port differs, shown with its first differing line), and LIVE_PASS or LIVE_DIFF for a live comparison with no recording.
- [ ] Any rule that ignores known varying text, such as a date, is written down and published. Where no rule is needed the rule file is empty, and the IFCAP pilot's five cases each had an empty one.
- [ ] The first comparison counts. Each difference is logged as a finding, corrected in a separate round, and reported separately.
- [ ] Where the original's behaviour differs from its own written specification, the port follows the original and the difference is logged in a conflict register.

## Reproducibility and exclusions
- [ ] Every capture is run three times and byte-compared. An entry point that is not reproducible across three runs is excluded, named, and counted in the published total.
- [ ] Entry points that read the clock, the job number or other per-process state are either given a pinned value or excluded by name. The exclusion list is published with the corpus.
- [ ] The harness runs under a wall-clock ceiling and cannot be hung by the code it is capturing. An entry point or input that does not terminate is excluded by name with its reason, not worked around.
- [ ] **Compile status is a gate per routine, not a warning.** A routine that reports a compile error has its object removed rather than left in place. A partially compiled routine still loads and returns plausible values for the lines that did compile, which would silently poison the corpus.
- [ ] Routines that cannot be compiled by the open-source runtime at all are reported with their reason. Some VistA routines carry branches written for the commercial runtime that the open-source compiler rejects outright, even when those branches never execute.

## Proving the corpus can fail
- [ ] A corpus that does not fail against a deliberately broken original is not an oracle.
- [ ] A published set of single, surgical mutations is applied to a copy of the pinned snapshot, the corpus is replayed, and **the number of entries each mutation turns red is published before any measured run begins.**
- [ ] The set includes no-op controls — a comment-only edit — which must turn nothing red. A mutation set where everything turns red proves only that the comparison is sensitive to any change at all.
- [ ] A mutation that turns nothing red identifies a hole in the input domain, and the hole is closed before the corpus is frozen.

## The corpus
- [ ] Recorded golden cases are available while the port is being built.
- [ ] **The extended corpus is recorded from the original after the port's code is finished, and the port never reads it.** The IFCAP pilot's ratio is the pattern: five golden cases against 231 held-out sessions.
- [ ] The extended corpus varies the data and the inputs so that a port cannot pass by having learned a few answers. The pilot varied status, order type, vendor, item count and item values, and added edge input sequences such as exit variants, misses, repeats and several records in one session.
- [ ] Inputs that reach parts not yet ported are recorded and reported as boundary findings, outside the match count. They are not failures of the method.
- [ ] The score is scenarios matching over scenarios captured.

## Deliverables
- [ ] An offline replay suite: the recorded cases replay against a port with no container runtime and no copy of the original needed.
- [ ] A live three-witness comparison tool that runs any typed input through the original and a port and reports one hash per witness.
- [ ] A corpus report with counts by class and verdict, listing every difference with its first differing line.
- [ ] A branch coverage map showing which branches are implemented and which no recorded case exercises. It doubles as the work list for the next round.
- [ ] A published exclusion register: every entry point and input excluded, with its reason and its class.
- [ ] Shared-foundation coverage: the harness is demonstrated end to end against the foundation packages the other initiatives call, including at least one option that changes data.

## What may be claimed
- [ ] Parity is claimed only with its scope: station, user, screen length, synthetic test data and one pinned image.
- [ ] No claim about behaviour on real patient or purchasing data.
- [ ] No claim of parity for any package without its own captured scenarios.

## Quality
- [ ] Reviewers can repeat every comparison themselves given the pinned image, the recorded case folders and the pinned toolchain.
- [ ] Standard Rust with no unsafe code for any tooling delivered as Rust.

## Corpus size and the write path
- [ ] The extended corpus holds at least 200 generated sessions per foundation package, plus that package's edge input sequences — exit variants, misses, repeats, and several records in one session. The IFCAP pilot's ratio of 5 recorded cases to 231 held-out sessions is the pattern.
- [ ] The write path is demonstrated on FileMan's enter-and-edit option, which creates and amends records through the data dictionary. It is the most widely exercised write path in the system, and every package that stores anything reaches the database through it.
- [ ] Session context is station 500, user DUZ `.5`, screen length 60, adopted from the IFCAP pilot which established and exercised them. It is recorded with every recording.

## Done when
- [ ] The three-witness comparison runs green on the foundation coverage including a write option, three capture runs are byte-identical, every published mutation turns at least one entry red, every no-op control turns none, and the exclusion register and coverage map are published.
