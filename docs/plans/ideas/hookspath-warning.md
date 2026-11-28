# Warn when the perimeter hook isn't active

**Priority:** low

## Goal

Have `record-check.py` warn when `git config core.hooksPath` doesn't point at `.githooks`
on the current clone, so a fresh clone isn't silently running with no perimeter check.

## Context

The bootstrap skill already says the hook is most often absent because `core.hooksPath`
is local config, and a fresh clone has no perimeter check until someone sets it. The
checker runs anyway, so it is the cheapest place to notice.

## Design / approach

One `git config --get core.hooksPath` call and a warning with the fix. Since 1.4.0 this
repo ships no checker: the change is a paragraph in section 1 of
`skills/bootstrapping-a-system-of-record/assets/checks.md` plus a new numbered `RC`
acceptance test, in one commit, with the blind dry run `CONTRIBUTING.md` requires. No new
dependencies: the specified check must still run on a bare Python 3.
