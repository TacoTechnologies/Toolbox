# Handoff: AjsAgent/one-package-tacotechnologies-toolbox

## What the work is for
Toolbox ships as one package, `com.tacotechnologies.toolbox`, so people new to Unity install one thing from one URL before the OpenUPM submission. The CoreUtils reference copy is removed in the same pull request.

## Where it stands
PR #140 is open. Core and Tools are folders inside the one package; the tests package is `com.tacotechnologies.toolbox.tests` and stays in the repository on purpose. `coreutils-COPY/` is removed. The main folder has this branch checked out, and the owner's check found the combined package correct.

## The next step
Rename the tests package's display name in `Packages/com.tacotechnologies.toolbox.tests/package.json` to "Toolbox Test Suite (this repository only)" once the design-loop hold is cleared, and reword the PR's manual check so the test suite is expected in the Package Manager list. After the owner merges PR #140: tag the old commit `archive/v1.0.0-two-packages`, move `v1.0.0` to the merge commit, and update the GitHub release text.

## What is unverified
The tests were not rerun after the coreutils-COPY removal, because that folder sat outside Assets and Packages. The test runs so far are batch runs on the ARM64 PC; nothing has run on the owner's x64 VM.

## Issue numbers
PR #140. No issue was opened, because the design loop was off for this folder when the work started.
