# Claude Code personal skills

Custom skills for [Claude Code](https://claude.com/claude-code). These live at
`~/.claude/skills/`, which makes them available in **every** project on the machine.

| Skill | What it does |
|---|---|
| `gauntlet-loop` | Turns a goal into a paste-ready builder/critic "gauntlet loop" prompt. |
| `review` | Structured code review with prioritized `[P0]`–`[P3]` findings. |
| `safe-pr-creator` | Branch + commit + PR via `gh`, safe with multi-line messages. |
| `eod-report` | EOD report lines from today's work, a branch, or a PR, in the `o<TAB>… (Done)` format. |

## Install on a new machine

Install Claude Code first (its built-in skills ship with the CLI), then:

```bash
# back up anything already there
mv ~/.claude/skills ~/.claude/skills.bak 2>/dev/null

git clone https://github.com/fritzryanmendoza/claude-skills.git ~/.claude/skills
```

Windows path: `C:\Users\<you>\.claude\skills\`

Verify with `/gauntlet-loop`, `/review`, `/safe-pr-creator`, or `/eod-report` in a new session.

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
