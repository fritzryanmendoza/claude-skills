---
name: eod-report
description: Writes Fritz's end-of-day (EOD) report lines from today's git work, a branch, or a GitHub PR, in his house format ("o<TAB>" bullet, one plain-language line per item, "Fix:" prefix for bugs, "(Done)" suffix). Use when the user types /eod-report or asks for an EOD report, end-of-day update, or daily status lines for their changes or a PR.
argument-hint: "[PR number/URL | branch | commit range | date]  (empty = today's work in this repo)"
---

# EOD report

Turn a set of changes into EOD report lines the user can paste straight into their report.

## 1. Work out what to report on

Read `$ARGUMENTS`:

- **PR number or URL** (`123`, `#123`, `https://github.com/.../pull/123`):
  `gh pr view <n> --json title,body,state,mergedAt,commits,files` and `gh pr diff <n>`.
  For several PRs, do each one.
- **Branch name**: commits on it that aren't on the base branch
  (`git log --no-merges <base>..<branch>`, base = `dev` if it exists, else `main`/`master`), plus `git diff <base>...<branch> --stat`.
- **Commit range** (`a..b`): `git log --no-merges a..b` and `git diff a..b --stat`.
- **A date or "yesterday"**: same as empty, for that day.
- **Empty**: today's work in the current repo:
  - `git log --all --no-merges --since=midnight --author="$(git config user.email)" --format="%h %s%n%b"`
  - uncommitted work: `git status --short` and `git diff --stat HEAD`
  - PRs the user opened or merged today: `gh pr list --author @me --state all --search "updated:>=<today>" --json number,title,state,mergedAt` (skip if `gh` isn't set up).

Commit subjects alone are often vague: read the diffs (or the PR body) enough to know what each change does for users or admins.

## 2. Group into pieces of work

One line per **piece of work**, not per commit. Fold follow-up commits ("fix typo", "address review", "tests", "pint") into the item they belong to. Drop pure housekeeping (formatting, dependency bumps, test-only changes) unless it was the day's actual task.

## 3. Write each line

- Starts with `o` followed by a real **TAB** character, not spaces.
- One sentence in plain language, starting with a verb: "Add…", "Build…", "Open…", "Create…", "Merge…", "Update…".
- Says what users or admins get. No class names, method names, file paths, or table names.
- Bug fixes start with `Fix: ` then say what no longer goes wrong, e.g. "so submitting … no longer fails with …".
- Extra detail stays on the same line after a colon, a comma, or "so…". **Never sub-bullets.**
- Ends with a status in parentheses:
  - `(Done)` for work that is committed and finished (merged, or in a PR ready for review).
  - For work that is clearly unfinished (uncommitted, WIP/draft PR, TODOs left), don't guess a marker: ask the user what status to put, and offer `(In progress)` as a default.

Example lines:

```
o	Add an After 50 overtime policy option (Done)
o	Fix: stop submissions from failing when a candidate's referred-by ID points to a candidate that doesn't exist (Done)
o	Add Settings > Merge Candidates to fold a duplicate candidate profile into a parent profile (Done)
```

## 4. Output

Give the lines in **one fenced code block** (so the TABs survive copying), nothing else inside it. Below the block, add at most one short line on anything you skipped or weren't sure about (e.g. "Left out the dependency bump" or "Not sure #142 is finished: marked Done"). If there was nothing to report, say so plainly instead of inventing lines.
