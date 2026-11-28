# A way for an existing record to pick up a newer checks specification

**Priority:** medium — every lesson added to `checks.md` after a record is bootstrapped never reaches that record
**Gate:** decision:Add an "updating the checks" procedure, and a per-version list of changed tests in `checks.md`, so a record bootstrapped on an older specification can catch up?

**Goal:** When the plugin's `checks.md` is newer than the checks in a record, a session
notices, runs the tests that are new, and brings the three checks up to date in one
commit, instead of the record keeping the holes that later releases closed.

## Context

As of `3efaabc` (2026-11-11), read on 2026-11-21.

- Since 1.4.0 (`3abb499`) the plugin ships no code. Each adopter's agent writes
  `scripts/record-check.py`, `scripts/agenda.py` and `.githooks/pre-commit` once, from
  `skills/bootstrapping-a-system-of-record/assets/checks.md`, and proves them against its
  71 acceptance tests (36 + 18 + 17).
- `CONTRIBUTING.md` (*The checks are a specification, not code*) makes every later fix "a change
  to the spec and a new or changed numbered test", because "a lesson not written as a test
  is a lesson the next freshly written checker will miss". That covers the next record.
  Nothing covers the records that already exist: their checks were written from the
  version of the day and stay there.
- The history says how often such lessons arrive. The repo's whole history up to `3efaabc`
  is 39 commits since 2026-09-21; 9 carry a `fix:` subject (a tenth is a `docs:` commit
  fixing a claim), and most were holes in exactly these checks: `5ee0e1d` (the hook
  word-split its file list), `a2247ae` (it read the working tree and lost accented paths),
  `538d153` (it missed a rename), `d39c37a`, `1ac6160`, `d6699ca` (marker parsing and the
  closed pipe).
- The pieces of an upgrade path exist and are not joined. `checks.md` opens with
  "Specification version: 1.4.0" and asks for a comment at the top of each check naming
  that version. `assets/AGENTS-sections.md` records `<PLUGIN VERSION>` in the adopter's
  agents file and says to re-run the tests "before changing one". Neither says what to do
  when the plugin moves on.
- The plugin does move on by itself: `CONTRIBUTING.md` (*Releasing*) notes that Claude Code
  auto-updates an installed plugin when its version changes. So the specification an
  adopter's session can read becomes newer than the checks in the repo, silently.
- `bootstrapping-a-system-of-record` says of itself "This skill runs once", and
  `maintaining-a-system-of-record` does not mention the checks' specification at all.
- Records bootstrapped on 1.3.0 or earlier hold the scripts the plugin then shipped (at
  `158ed7a`: `assets/record-check.py` and `assets/agenda.py`, copied unchanged, and
  `assets/pre-commit-perimeter.sh`, copied with its placeholders filled). They carry no
  specification comment.
- `checks.md` has no list of what changed between versions, so an agent comparing 1.4.0
  with a later file would have to diff 440 lines of prose from memory it does not have.

## Design

1. **`checks.md` gains a short "Changes by specification version" section**: per version,
   the ids of the tests added or changed and one line on the hole each closes. The
   `CONTRIBUTING.md` rule becomes: a behaviour change is the spec, the numbered test, **and its
   line in that list**, in one commit. The same rule gains a new clause, which `CONTRIBUTING.md`
   does not state today: test ids are never reused or renumbered, so the list stays
   valid.
2. **The bootstrap skill gains a section, "The repo already has checks"**, next to *The
   repo already has a record*:
   - read the version in each check's top comment, or in the agents file; none means
     "written before 1.4.0, treat as unknown";
   - same version as `checks.md`: nothing to do;
   - older: tell the human in one sentence what changed, copy the checks to a scratch
     directory outside the record, run the tests listed for the versions in between
     (unknown version: all of them), fix what fails, re-run the whole section for any
     check that was edited, then update the comment and the agents file's version in one
     commit. The hook's real settings are never used in the scratch run; the fabricated
     test values are.
   - never rewrite a check from scratch when it passes, and never change a test to fit a
     check.
3. **One line in `assets/AGENTS-sections.md`**, beside the existing version sentence, so
   the path is reachable from what every session loads: if the installed plugin's
   `checks.md` names a later version than this file does, follow the bootstrap skill's
   *The repo already has checks* before relying on the checks.
4. The bootstrap skill's `description` gains the trigger words ("update the checks", "the
   plugin updated"), since the description decides whether the skill loads.
5. The README's *What the tooling covers* says the cost plainly: an update is a short
   agent task per record, not an automatic one.

Release: `skills/` changes, so the version is bumped in all four manifests; `checks.md`
changes, so the blind dry run `CONTRIBUTING.md` requires is run first, including one upgrade
from a 1.4.0-written set of checks.

**What it cannot do:** it reaches a record only when a session opens there with a newer
plugin and reads the agents file's line. Records bootstrapped before this ships do not
have that line; they are reached only by the README and the release note. Say so.

**Alternatives considered:**
- *A third skill, `updating-the-checks`.* Its own trigger would be cleaner, but every
  loaded skill competes for attention in every session, and `GEMINI.md` and four manifests
  grow for a task that runs a few times a year. Lost to a section in the skill that
  already owns `checks.md`.
- *Put the procedure in `maintaining-a-system-of-record`.* That skill is the convention
  and names none of the three checks or `checks.md` (it mentions a pre-commit hook only
  generically, in a perimeter example); it would have to reach into the other skill's
  assets.
- *Have `record-check.py` print its specification version and compare.* The check cannot
  see the plugin, and a network lookup would break the README's "no network requests".
- *Do nothing; adopters re-bootstrap.* The bootstrap never overwrites an existing agents
  file and has no step for existing checks, so today the honest answer to "how do I
  update" is "by hand".

**Testing strategy:** a dry run in a scratch repo: checks written from 1.4.0's `checks.md`,
then the procedure followed against a specification with one added test that those checks
fail. Expected: only that test is reported, the check is patched, the version comment and
agents file move, one commit. A second run with the 1.3.0 scripts from `158ed7a` covers
the "unknown version" branch.

## Paths

As of 2026-11-21:

- `skills/bootstrapping-a-system-of-record/assets/checks.md`
- `skills/bootstrapping-a-system-of-record/SKILL.md`
- `skills/bootstrapping-a-system-of-record/assets/AGENTS-sections.md`
- `README.md`
- `CONTRIBUTING.md`
- `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `gemini-extension.json`

## Approval

**Needs your yes** — the `Gate` question; recommended answer: yes, because the repo's own
rule turns every lesson into a test, and without this each test only ever protects records
that do not exist yet. The repo has no `## Approval` section, so nothing here is
pre-approved.

## Out of scope

- Updating the adopter's agents-file wording when a rule changes (the idea
  `rule-restatement-drift` notes the same gap for the evidence rule).
- Any automatic or scheduled update. A human hears about it and a session does it.
- Shipping a migration script: this repo holds no code.
- Building anything while `main` is under the push freeze for the directory review. The
  freeze is not stated at `3efaabc`; it is in two local commits not yet pushed (`b94def0`,
  `439eab7`), whose plan headers read "`main` push freeze until the directory reviewer
  decides on 1.4.0 (recheck 2026-11-24)".
