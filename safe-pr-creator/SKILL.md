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

### 2. Record the base branch — it's the branch you're on now

The PR's base is **whatever branch is checked out when this skill starts**. On `dev`, the base is `dev`. On `master`, the base is `master`. On `master-copy`, the base is `master-copy`. The same goes for any other branch. Never swap in the repo's default branch, `dev`, or any other branch, and don't guess the base from naming conventions or recent PRs.

Record it **before** creating the new branch, because `git checkout -b` replaces it as the current branch:

```bash
git branch --show-current
```

Note the printed name and use it as `<base-branch>` in step 5. Shell variables don't carry over between separate tool calls, so write the name into the command itself.

- If the command prints nothing (detached HEAD), stop and ask the user which base to use.
- Check that the base exists on the remote with `git ls-remote --exit-code --heads origin <base-branch>`. If it doesn't, stop and report it, because a PR can't target a branch GitHub doesn't have.
- If `git rev-list --count origin/<base-branch>..<base-branch>` is not `0`, the local base has unpushed commits, and they will show up in the PR. Tell the user before pushing.
- Always pass `--base <base-branch>` to `gh pr create`. Without it, `gh` targets the repo's default branch, which is exactly what this step prevents.

### 3. Generate the branch name and commit message

- **Branch name**: short, kebab-case, descriptive of the change — e.g. `fix-date-formatting-bug`, `add-retry-logic-to-fetch`. Prefix with `feat/`, `fix/`, or `chore/` if the repo's existing branches follow that convention (check with `git branch -a` if unsure).
- **Commit message**: a concise imperative summary line (~50 chars), optionally followed by a blank line and further detail. Follow the repo's existing commit style if one is apparent from `git log --oneline -10`.
- **PR summary**: a clear, bulleted list of what changed and why. Group related changes; skip trivial ones like formatting-only diffs unless that's the whole PR.

### 4. Write commit message and PR body to temp files — never inline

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
gh pr create --base <base-branch> --body-file=/tmp/pr_body.md --title "<PR title>"
```

### 5. Create the branch, commit, and PR

Typical sequence, where `<base-branch>` is the branch recorded in step 2:

```bash
git checkout -b <branch-name>
git add <files>
git commit -F /tmp/commit_msg.txt
git push -u origin <branch-name>
gh pr create --base <base-branch> --title "<PR title>" --body-file=/tmp/pr_body.md
```

`gh pr create` prints the PR URL to stdout on success — capture it, since that's the one thing the user needs back.

### 6. Clean up temp files

Once the command chain has succeeded, remove the temp files:

```bash
rm -f /tmp/commit_msg.txt /tmp/pr_body.md
```

Skip this if any step failed — leave the files in place so you (or the user) can inspect or retry without regenerating the text.

## Output rules

Your final response to the user should contain the deliverables and nothing else — no "Sure, I'll get started" preamble, no "Let me know if you need anything else" close. Start directly with the branch name, then the base branch, then the commit message, then the summary, then the PR URL once it exists.

Formatting constraints, because this output may be parsed or copy-pasted into other tools:

- Plain UTF-8 Markdown only. Standard straight quotes (`'` or `"`), never curly/smart quotes.
- Standard hyphens (`-`) for bullets.
- No raw backslashes in the summary — use forward slashes for paths (`src/utils/date.js`, not `src\utils\date.js`).
- Wrap all code, variable names, file paths, and branch names in backticks.

### Example final response

```
Branch: `fix-timezone-offset-bug`

Base: `dev`

Commit: `fix(dates): correct timezone offset calculation in formatDate`

Summary:
- Fixed off-by-one error in `formatDate` when converting to UTC
- Added a regression test in `tests/date.test.js`
- Updated the `CHANGELOG.md` entry

PR: https://github.com/org/repo/pull/123
```

## If something fails partway through

Report exactly which step failed and why (e.g. "`gh pr create` failed: no `gh auth` session found — run `gh auth login` first"), and leave the temp files in place. Don't silently retry with a different approach that skips the file-based pattern above — that's the part most likely to cause corruption if worked around.
