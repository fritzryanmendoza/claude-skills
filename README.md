# Claude Code personal skills

Custom skills for [Claude Code](https://claude.com/claude-code). These live at
`~/.claude/skills/`, which makes them available in **every** project on the machine.

| Skill | What it does |
|---|---|
| `gauntlet-loop` | Turns a goal into a paste-ready builder/critic "gauntlet loop" prompt. |
| `review` | Structured code review with prioritized `[P0]`–`[P3]` findings. |
| `safe-pr-creator` | Branch + commit + PR via `gh`, safe with multi-line messages. |
| `eod-report` | EOD report lines from today's work, a branch, or a PR, in the `o<TAB>… (Done)` format. |
| `ste-lite` | Simple, clear English (about 80% of ASD-STE100) for replies, code comments, commits and PRs. |

## Install on a new machine

Install Claude Code first (its built-in skills ship with the CLI), then:

```bash
# back up anything already there
mv ~/.claude/skills ~/.claude/skills.bak 2>/dev/null

git clone https://github.com/fritzryanmendoza/claude-skills.git ~/.claude/skills
```

Windows path: `C:\Users\<you>\.claude\skills\`

Verify with `/gauntlet-loop`, `/review`, `/safe-pr-creator`, `/eod-report`, or `/ste-lite` in a new session.

## Pull later updates

```bash
git -C ~/.claude/skills pull
```

## Settings (optional)

`settings.json.example` holds the preferred `~/.claude/settings.json`.
Copy it one level up if you want the same defaults:

```bash
cp ~/.claude/skills/settings.json.example ~/.claude/settings.json
```

`CLAUDE.md.example` holds the preferred `~/.claude/CLAUDE.md`. It turns on
`ste-lite` in every session, so replies and code comments use simple English
without typing `/ste-lite`:

```bash
cp ~/.claude/skills/CLAUDE.md.example ~/.claude/CLAUDE.md
```
