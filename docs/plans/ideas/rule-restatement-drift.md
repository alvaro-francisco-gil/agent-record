# The evidence rule says four in the skill and three everywhere else

**Priority:** high — the rule the repo calls its core has shipped in two disagreeing copies in every release from 1.1.0 to 1.4.0
**Gate:** decision:Fix the two stale restatements of the evidence rule (README and the agents-file template) and add two one-line CI steps that hold the rule headlines and the test counts together?

**Goal:** Every place that restates a rule says what `maintaining-a-system-of-record` says,
and the two restated things a line of shell can compare (the six rule headlines, the
acceptance-test counts) are compared in CI, so the next rule change cannot ship in one
copy only.

## Context

As of `3efaabc` (2026-11-11), read on 2026-11-21.

- `skills/maintaining-a-system-of-record/SKILL.md`, *Rule 2 — the evidence rule*, names
  **four** ways the rule gets broken. The fourth, "Fabricating the parts of a real total",
  was added in `1ac6160` (2026-09-23, "fix: the question decides, not the backticks;
  release 1.1.0"). The skill calls it "the most tempting of the four" and "the worst".
- `README.md`, *The six rules*, rule 2, still says "Three ways this rule gets broken" and
  lists rounding, an invented metric and filler. `1ac6160` edited the README (18 lines) and
  did not touch that sentence.
- `skills/bootstrapping-a-system-of-record/assets/AGENTS-sections.md`, *The evidence rule*,
  lists the same three ("Never round a number up, never invent a metric, and never write
  plausible filler"). `1ac6160` did not touch the file. This copy matters most: it is
  filled and committed as the adopter's agents file, which the template's own header calls
  "owned by the repo from the first commit, not by the skill that wrote it", and which is
  what every session in that repo loads. Every record bootstrapped since 1.1.0 carries an
  evidence rule without the failure the skill calls the worst.
- Five releases shipped that way: 1.1.0, 1.1.1, 1.2.0, 1.3.0, 1.4.0.
- Two more things `1ac6160` added to the skill appear in neither copy: "correct it forward"
  (Rule 1) and "where a fact came in is part of the fact" (Rule 2). Those are omissions
  from a summary, not contradictions, and are listed here so the fix decides on them once.
- `CONTRIBUTING.md`, *Single source of truth*, says the README restatement "is the one permitted
  copy". That is not true of the repo it describes: `AGENTS-sections.md` restates rules 1
  to 6 as well, by necessity, because it becomes someone else's instructions. The policy
  names one copy, so the second is the one nobody checks.
- `.github/workflows/validate.yml` compares versions, frontmatter and `GEMINI.md` imports.
  Nothing compares a restatement with its source.
- The README also restates the acceptance-test counts ("36 for the checker, 18 for the
  agenda, 17 for the hook"). They match `assets/checks.md` today (RC1–RC36, AG1–AG18,
  HK1–HK17). `CONTRIBUTING.md` requires a new numbered test for every behaviour change, so these
  numbers move with every release of `checks.md`, and nothing holds the README to them.
- The rule headlines already almost match: the skill's numbered list and the README's bold
  headlines are word for word the same for rules 1, 3, 4, 5 and 6. Rule 2 is "Every claim
  traces to a source file." in the skill's list and "Every claim in an outgoing document
  traces to a source file." in the README (and in the skill's own section body).
- Two ideas in `docs/plans/ideas/` repeat the stale count as of `3efaabc`:
  `claim-check-skill.md` ("the three named failure modes") and `fabrication-evaluation.md`
  (prompts for three failures). The enhancement pass that filed this idea proposed
  corrected copies of both.

## Design

Three parts, one release.

1. **Bring the two copies up to the skill.** The README's rule 2 says four and names the
   fourth in one clause, with the instruction that goes with it: report a discrepancy,
   never invent the difference. The README's next sentence, "The third is the common
   one", must still point at filler after the edit. The template's evidence rule gains the
   same clause. Decide
   in the same edit whether "correct it forward" and "write where a fact came in" get one
   sentence each in the template; recommended yes for the template (it is what the
   adopter's sessions actually load), no for the README (a summary may leave things out).
2. **Name both copies in `CONTRIBUTING.md`.** *Single source of truth* lists the two permitted
   restatements, the README and `assets/AGENTS-sections.md`, and says a rule change touches
   all three files in one commit.
3. **Two CI steps, a line or two each**, in the style of the existing ones:
   - the six headlines in the skill's numbered list equal the six bold headlines in the
     README (rule 2's wording is aligned first, to the longer form);
   - the three counts in the README equal the number of `RC`, `AG` and `HK` tests in
     `checks.md`. Count the definitions (lines that start `- **RC1.**`), not every
     mention: `HK17` also appears in the prose of the hook's description.

   Illustrative only, not the final lines:
   `diff <(grep -E '^[1-6]\. ' skills/maintaining-a-system-of-record/SKILL.md) <(grep -oE '^\*\*[1-6]\. [^*]+' README.md | tr -d '*')`.

What CI cannot do is read prose: no line of shell knows that "three ways" should be
"four". The steps catch a renamed or added rule and a stale count; the body of each rule
stays a reviewer's job, which is why part 2 names the files.

Release: the template sits under `skills/`, so CI requires a version bump; all four
manifests in the same commit. Records already bootstrapped keep their three-item evidence
rule; say so in the commit message, since nothing reaches them (`checks-upgrade-path`, an
idea proposed in the same enhancement pass and not in the repo at `3efaabc`, covers the
checks and not the agents file).

**Alternatives considered:**
- *README stops restating the rules and links to the skill.* Removes the drift, and removes
  the page a reader sees before installing anything, which is what the directory listing
  shows. Lost.
- *An HTML comment beside each rule in the skill naming where it is restated.* The skill is
  loaded into context in every session; a maintainer's note there costs every adopter
  attention. Lost.
- *Fix the two sentences and add no check.* That is the state `1ac6160` left: a careful
  commit that edited the README and still missed the line.

**Testing strategy:** before the fix, run each new CI line by hand and see it fail on
`3efaabc` where it should (rule 2's headline differs); after the fix, see it pass. Then
change one headline and one count locally and see each step fail.

## Paths

As of 2026-11-21:

- `README.md`
- `skills/bootstrapping-a-system-of-record/assets/AGENTS-sections.md`
- `skills/maintaining-a-system-of-record/SKILL.md` (only if rule 2's headline is aligned on the skill's side)
- `CONTRIBUTING.md`
- `.github/workflows/validate.yml`
- `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `gemini-extension.json`

## Approval

**Needs your yes** — the `Gate` question; recommended answer: yes, because the adopter's
own agents file currently teaches three of the four failures and the repo's policy says
this kind of drift must not ship. The repo has no `## Approval` section, so nothing here is
pre-approved.

## Out of scope

- Rewriting the README's restatement or shortening it.
- Updating agents files in records that already exist.
- Checking prose against prose in CI. Each step stays a line or two, as `CONTRIBUTING.md` asks.
- Building anything while pushes to `main` wait on the directory review of 1.4.0. At
  `3efaabc` that is the `blocked` gate of `docs/plans/ongoing/directory-without-scripts.md`;
  two later local commits (`b94def0`, `439eab7`, 2026-11-21, not on `origin/main`) name it
  a push freeze, recheck 2026-11-24. This fix needs a version bump, so it waits for that.
