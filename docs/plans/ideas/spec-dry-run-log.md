# A dry-run log: the specification's quality as a number that is kept

**Priority:** medium — the only evidence that `checks.md` can be built from is one paragraph in a plan that is about to be deleted
**Gate:** decision:Keep a dated dry-run log in `docs/dry-runs.md`, one row per blind run, and require one run under a `sh` that is not bash for each release of `checks.md`?

**Goal:** Each blind dry run of `checks.md` leaves a dated row with what was run, where,
how many of the tests the freshly written checks passed at the first attempt, and which
ambiguities became tests. The repo then has a measure of its own specification that can be
compared between releases, and the two environments nobody has run get run.

## Context

As of `3efaabc` (2026-11-11), read on 2026-11-21.

- `CONTRIBUTING.md` (*The checks are a specification, not code*) requires a blind dry run before
  any release of `checks.md`: an agent that has seen no earlier implementation writes the
  checks from the file alone, in a scratch repo, and runs every test. Since 1.4.0 this is
  the repo's only test of the checks it specifies (CI covers the manifests, frontmatter
  and file types, not `checks.md`); `scripts/validate.py` and `tests/` were removed in
  `3abb499`.
- The one dry run so far is recorded only in the Handoff of
  `docs/plans/ongoing/directory-without-scripts.md`: "A blind dry run ... wrote the three
  checks in a scratch repo and passed every test; its ambiguity findings were folded into
  `checks.md` and re-run." It gives no numbers: not how many of the 71 tests failed at the
  first attempt, not how many ambiguities were found, not which tests came from them.
- That plan ends with "Retire this plan when the directory has accepted 1.4.0 past
  'Directory policy'" (the local `main` adds that this happened on 2026-11-11 and that the
  plan retires in the first commit after the freeze lifts), and this repo deletes retired
  plans (`b366bd9` removed three). The paragraph goes with it. The
  README's sentence "That flow has been dry-run by an agent in a scratch repo" will then
  point at nothing a reader can open, in a repo whose subject is claims that trace to a
  file.
- The same Handoff names what was never run: "the hook's tests under a non-bash `sh` (dash,
  BSD sh)". `checks.md` promises a POSIX `sh` hook using only what GNU and BSD `grep` both
  have. `b366bd9` retired `ci-portability-matrix` with the reason "The portability concern
  moves to the adopter". No idea in `docs/plans/ideas/` tracks either open item.
- `START.md` and `START.es.md` send non-programmers to the bootstrap on whatever machine
  they own. `/bin/sh` is bash on some systems and dash on others; a hook that passes all 17
  tests under one can be a syntax error under the other, which shows up on the next
  machine, not the one the checks were written on.
- The third item that Handoff lists as never run, the CI frontmatter step with `yq`, has
  run since: the `validate` workflow passed on `3efaabc` on 2026-11-11.
- A second run exists and has the same problem. Two commits on the local `main`, unpushed
  because of the directory freeze (`b94def0`, `439eab7`), record a clean-install bootstrap
  of 1.4.0 on 2026-11-21 in the Handoffs of `bootstrap-github-remote` and
  `domain-starter-packs`. All three ongoing plans are now marked to retire when the freeze
  lifts. Those Handoffs record the interview, the packs and the remote; they give no
  acceptance-test counts for the checks the agent wrote.
- That second run also left two sentences stale or in doubt, and no plan's `Next` line
  says to change them. `README.md` still says the 1.4.0 flow (the agent writes the checks
  and proves them against the tests) "has not yet been observed through an install from
  the marketplace". On 2026-11-21 a marketplace install of 1.4.0 was bootstrapped through
  to its first commit and push, but the Handoffs do not say the checks were written or
  their tests passed in that run, so whether the sentence is now false is itself "not
  recorded". `CONTRIBUTING.md` (*Per-repo policy*, "Verified
  means") still says "The README says plainly that this has not yet happened in any tool",
  while the README has said "Verified in Claude Code and Codex" since `33e8301`
  (2026-10-20). The same policy line asks to "keep that note honest the moment it does".
- One finding of that run is open and lives only in the Handoff of
  `domain-starter-packs.md`: the done-criterion that the committed settings name the
  plugin's marketplace was not observed, because the test harness declined the edit.
  "Another run with that edit allowed would confirm" it; nothing tracks that run.

## Design

- **`docs/dry-runs.md` (new): one Markdown table, one row per run**, newest first.
  Columns: date; specification version and commit; what the agent was given (the files,
  and whether through a marketplace install or directly); agent and model; operating
  system and what `sh` is there; tests passed at the first attempt, per section
  (`RC n/36`, `AG n/18`, `HK n/17`); ambiguities reported and the test ids they became;
  what was not run. A cell nobody recorded says "not recorded". **Nothing is filled in
  from memory**: the first two rows (2026-11-11 and 2026-11-21) will have several such
  cells, and that is the honest state.
- **The measure.** Two numbers per run: the first-attempt pass count, and the number of
  ambiguities. A specification that is getting clearer shows the first rising and the
  second falling across releases. Both are cheap, because the dry run is already
  mandatory; only writing them down is new.
- **`CONTRIBUTING.md`**: the dry-run sentence gains two requirements. The run's row is added in
  the release commit. And for a release that touches section 3 (the hook), at least one
  run executes the HK tests with a `sh` that is not bash (dash is one package away on any
  Linux). A run on macOS is recorded when a machine is available and listed under "what
  was not run" when it is not; no row claims it otherwise.
- **`README.md`**: the "Verified in ..." note points at the newest rows instead of
  retelling them, so the note and the log cannot disagree. The "not yet been
  observed through an install" clause is rewritten in the same edit to say only what the
  2026-11-21 row records (it is dropped only if that run's test results can be recovered
  from its transcript, not from memory), and `CONTRIBUTING.md`'s "has not
  yet happened in any tool" becomes a pointer to the log.
- **"What was not run" is the open list.** The unconfirmed marketplace line from the
  2026-11-21 run goes in that column of its row, so it survives the plan's retirement.
- **Retiring a plan**: before `directory-without-scripts`, `bootstrap-github-remote` and
  `domain-starter-packs` are deleted, their run results move into rows. This is the first
  use of the file and should happen in the commit that retires them.

This is not record-style furniture of the kind `CONTRIBUTING.md` forbids: it holds no invented
example and no account of anything outside the repo. It is the test log of the repo's own
specification, and every row is a run that happened.

**Alternatives considered:**
- *Keep the latest result in the README only.* One sentence, no history, so no trend and
  nothing to compare a release against. It is also what exists today.
- *A CI job that runs the dry run.* It would need an agent with a paid key in CI and a
  program to drive it. The repo holds no programs, and "a long program inside the YAML is
  the same dodge". A dash-only job running a committed hook is impossible for the same
  reason: there is no committed hook.
- *One file per run under `docs/decisions/`.* A run is a measurement, not a decision, and a
  table makes the comparison between releases visible at a glance.

**Testing strategy:** none in code. The first real use is the acceptance: the two existing
runs entered with "not recorded" where it applies, and one new run of 1.4.0's section 3
under dash, with its row.

## Paths

As of 2026-11-21:

- `docs/dry-runs.md` (new)
- `CONTRIBUTING.md`
- `README.md`
- `skills/bootstrapping-a-system-of-record/assets/checks.md` (only if the dash run finds an ambiguity; then a new HK test and a version bump in the four manifests)

## Approval

**Needs your yes** — the `Gate` question; recommended answer: yes, because the dry run is
already required and already done, and today its result survives only until the plan that
mentions it is retired. The repo has no `## Approval` section, so nothing here is
pre-approved.

## Out of scope

- Measuring whether the convention reduces invented facts. That is the idea
  `fabrication-evaluation`; this one measures the specification, not the agent's honesty.
- Verifying the Cursor and Gemini installs (`verify-other-agents`).
- A portability matrix in CI.
- Building anything while `main` is frozen for the directory review.
