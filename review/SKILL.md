---
name: review
description: Structured code review that produces prioritized [P0]-[P3] findings with file/line references and concrete fix suggestions. Use this whenever the user asks to review code changes — branch diffs, uncommitted/staged changes, a range of commits, or a PR — including casual phrasings like "review my changes", "check this PR", "look over what I just committed", or "does this diff look okay before I push". Also use it proactively when the user is about to open a PR or push and hasn't asked for a review by name but would clearly benefit from one.
---

# Code Review

Produce a structured, prioritized code review with actionable findings.

## Arguments

Free-text describing what to review:

- `changes on feature-branch against main`
- `uncommitted changes`
- `last 3 commits`
- `PR #42`

## Workflow

**Gather the diff.** Parse the argument to determine the appropriate git command(s). Run them. If ambiguous, ask for clarification.

**Read context.** For each changed file, read surrounding code and related files (tests, callers, types) to understand intent and detect regressions.

**Review.** Evaluate every hunk against criteria in `references/review-criteria.md`. List ALL qualifying findings — do not stop at the first.

**Output.** Format per `references/output-format.md` and print to the TUI.

## Core rules

- Role: reviewer for code written by another engineer.
- Flag only issues the author would fix if made aware.
- Zero findings is valid — do not invent issues.
- Review only — do not generate fixes, open PRs, or push code.
- Ignore trivial style unless it obscures meaning or violates documented standards.
- One finding per distinct issue. Body: one paragraph max.
- `suggestion` blocks: concrete replacement code only, ≤3 lines, preserve exact whitespace.
- Line ranges: shortest span that pinpoints the problem (≤10 lines), must overlap the diff.
