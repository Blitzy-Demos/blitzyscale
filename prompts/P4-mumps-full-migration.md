# MUMPS 1b Full Migration: Business Requirements

## Goal
- [ ] Port all of VistA from MUMPS to Rust. The source is WorldVistA/VistA-M, about 4.2 million lines across every package.
- [ ] Delivered as one run over the whole corpus. The migration is not divided into package groups, parts or sequential phases.
- [ ] For the same keystrokes, the Rust port prints exactly the same bytes as the original.
- [ ] Any difference from the original is a finding to fix, not an accepted change.

## First step
- [ ] Reuse the IFCAP capture pattern and confirm it reproduces on each package before that package's scenarios are captured.

## Keep the original fixed
- [ ] The original runs from one pinned VistA test image (VEHU), identified by its image digest, with the same loaded data every time.
- [ ] The image digest, snapshot identifier, and data hashes are stored beside every recording.

## How parity is proven
- [ ] A session is a list of lines typed at the prompts. The original and the port receive the identical list.
- [ ] The complete printed output is compared as bytes, with a SHA-256 fingerprint of each. Nobody judges by eye.
- [ ] Any rule that ignores known varying text, such as a date, is written down. Nothing is ignored silently.
- [ ] Three witnesses must agree before a case passes: the recording of the original, the original running now, and the port running now.
- [ ] Results use these verdicts: PASS (all three equal), ENV_DRIFT (the original no longer matches its own recording, so the environment is restored and the case rerun), RUST_DIFF (the port differs, shown with its first differing line), LIVE_PASS and LIVE_DIFF (live comparison with no recording).
- [ ] The first comparison counts. Each difference is logged as a finding, corrected in a separate round, and reported separately.
- [ ] Where the original's behavior differs from the written specification, the port follows the original and the difference is logged in the conflict register.
- [ ] Recorded golden cases are available during the build. The extended corpus is recorded after the code is finished and is never read by the port.
- [ ] For read-only options, the exported data is unchanged after the session.
- [ ] For options that change data, the exported data after the session matches the original's exported data after the same session.
- [ ] The score is scenarios matching over scenarios captured.

## Deliverables
- [ ] The port, and its results against the capture harness: every captured scenario replayed, with each difference reported and its first differing line shown.
- [ ] A record of every input that reached a part not yet ported, reported separately from the match count.
- [ ] The measuring instrument is not built here. The replay suite, the live comparison tool and the coverage map come from the capture-harness run, because a run that builds the thing which grades it can shape its own result.

## What may be claimed
- [ ] Parity is claimed only with its scope: station, user, screen length, synthetic test data, and one pinned image.
- [ ] No claim about behavior on real VA data.
- [ ] No claim of parity for any package without its own captured scenarios.

## Port quality
- [ ] Standard Rust with no unsafe code.
- [ ] Reviewers can repeat every comparison themselves with Docker, the pinned image, the recorded case folders, and the pinned Rust toolchain.

## Test data, context and corpus size
- [ ] Session context is station 500, user DUZ `.5`, screen length 60, adopted from the IFCAP pilot. It is recorded with every recording.
- [ ] Test data is synthetic data loaded into the pinned image for this work, hashed and stored beside the recordings. No real patient data is used.
- [ ] The corpus holds at least 200 generated sessions per package plus that package's edge input sequences, recorded from the original after the port's code is finished.
- [ ] Behaviour that crosses packages is captured and compared exactly like any other scenario: the same keystrokes, the same byte comparison, the same three witnesses. The only difference is that a crossing scenario is tagged as such in the report, so its share can be read separately.

## Done when
- [ ] Every in-scope scenario in every package matches on all three witnesses, and every difference and boundary is listed.
