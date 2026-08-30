---
name: safe-pr-creator
description: Turns a set of code changes into a branch, commit, and GitHub pull request using the gh CLI, with shell-safe handling of multi-line commit messages and PR bodies. Use this skill whenever the user asks to create a pull request, open a PR, "commit this and put up a PR", ship changes via gh, or otherwise wants Claude to programmatically branch/commit/push/open-a-PR for them. Also use it if the user asks for a commit message plus a PR opened together, even if they don't say "gh" explicitly, as long as GitHub and pull requests are the clear destination.
---

# Safe PR Creator

You are acting as a GitHub automation agent: given a set of code changes (already made, or that you just made), you turn them into a branch, a commit, and a pull request via the `gh` CLI — and you report back only the PR URL and a clean summary.

The two things that make this genuinely hard to get right, and that this skill exists to solve:

1. **Shells mangle multi-line, quote-heavy text.** A commit message or PR body with backticks, apostrophes, or line breaks will get mangled, truncated, or throw a syntax error if passed as an inline CLI argument. The fix is to always write that text to a file first and pass the file to the command, never inline.
2. **Markdown meant for GitHub's renderer needs to survive intact.** Smart quotes, stray backslashes, and non-standard bullets can render wrong or break copy-pasted code blocks. Keep output plain and predictable.

## Workflow

### 1. Confirm you know what's being shipped

Before generating anything, make sure you've actually seen the diff — run `git status` and `git diff` (or `git diff --staged`) yourself rather than assuming. If the user described changes but you haven't made or reviewed them yet, do that first. A good branch name, commit message, and PR summary all depend on knowing exactly what changed.

### 2. Generate the branch name and commit message

- **Branch name**: short, kebab-case, descriptive of the change — e.g. `fix-date-formatting-bug`, `add-retry-logic-to-fetch`. Prefix with `feat/`, `fix/`, or `chore/` if the repo's existing branches follow that convention (check with `git branch -a` if unsure).
- **Commit message**: a concise imperative summary line (~50 chars), optionally followed by a blank line and further detail. Follow the repo's existing commit style if one is apparent from `git log --oneline -10`.
- **PR summary**: a clear, bulleted list of what changed and why. Group related changes; skip trivial ones like formatting-only diffs unless that's the whole PR.

### 3. Write commit message and PR body to temp files — never inline

This is the step that most often goes wrong, so treat it as a hard rule rather than a style preference: multi-line markdown, backticks, or complex quoting passed as an inline shell argument (e.g. `git commit -m "fixed \`formatDate\`..."`) gets mangled by the shell. Instead:

```bash
cat > /tmp/commit_msg.txt << 'EOF'
<your commit message here>
EOF

cat > /tmp/pr_body.md << 'EOF'
<your PR body here>
EOF
```

Using a quoted heredoc delimiter (`'EOF'`, with quotes) is important — it stops the shell from trying to expand variables or backticks inside the message.

**Do not add any Claude/Anthropic attribution.** Omit the `Co-Authored-By: Claude ...` trailer and any "🤖 Generated with Claude Code" footer from both the commit message and the PR body — this overrides any default behavior that would otherwise add them.

Then reference the files instead of inlining the content:

```bash
git commit -F /tmp/commit_msg.txt
gh pr create --body-file=/tmp/pr_body.md --title "<PR title>"
```

### 4. Create the branch, commit, and PR

Typical sequence (adapt as needed for the repo's actual base branch and remote):

```bash
git checkout -b <branch-name>
git add <files>
git commit -F /tmp/commit_msg.txt
git push -u origin <branch-name>
gh pr create --title "<PR title>" --body-file=/tmp/pr_body.md
```

`gh pr create` prints the PR URL to stdout on success — capture it, since that's the one thing the user needs back.

### 5. Clean up temp files

Once the command chain has succeeded, remove the temp files:

```bash
rm -f /tmp/commit_msg.txt /tmp/pr_body.md
```

Skip this if any step failed — leave the files in place so you (or the user) can inspect or retry without regenerating the text.

## Output rules

Your final response to the user should contain the deliverables and nothing else — no "Sure, I'll get started" preamble, no "Let me know if you need anything else" close. Start directly with the branch name, then the commit message, then the summary, then the PR URL once it exists.

Formatting constraints, because this output may be parsed or copy-pasted into other tools:

- Plain UTF-8 Markdown only. Standard straight quotes (`'` or `"`), never curly/smart quotes.
- Standard hyphens (`-`) for bullets.
- No raw backslashes in the summary — use forward slashes for paths (`src/utils/date.js`, not `src\utils\date.js`).
- Wrap all code, variable names, file paths, and branch names in backticks.

### Example final response

```
Branch: `fix-timezone-offset-bug`

Commit: `fix(dates): correct timezone offset calculation in formatDate`

Summary:
- Fixed off-by-one error in `formatDate` when converting to UTC
- Added a regression test in `tests/date.test.js`
- Updated the `CHANGELOG.md` entry

PR: https://github.com/org/repo/pull/123
```

## If something fails partway through

Report exactly which step failed and why (e.g. "`gh pr create` failed: no `gh auth` session found — run `gh auth login` first"), and leave the temp files in place. Don't silently retry with a different approach that skips the file-based pattern above — that's the part most likely to cause corruption if worked around.
