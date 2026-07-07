# Claude Code: getting started well

Claude Code is an agentic coding tool that works in your terminal (plus desktop app, web,
and IDE extensions). It reads your codebase, edits files, runs commands, and manages git —
with your permission.

## Install and first run

```bash
npm install -g @anthropic-ai/claude-code   # or: curl -fsSL https://claude.ai/install.sh | bash
cd your-project
claude
```

First-session checklist:

1. Run `/init` to generate a `CLAUDE.md` for the project (then edit it — see
   [02-claude-md-memory.md](02-claude-md-memory.md)).
2. Ask an orientation question before asking for changes: "Give me an overview of this
   codebase — architecture, entry points, how tests run." Cheap, and it seeds the session
   with the right context.
3. Learn the three keys: `Esc` interrupts Claude mid-action (use it early and often),
   `Shift+Tab` cycles permission modes, `Tab` toggles extended thinking.

## Permission modes

- **Default**: asks before edits and commands — right for unfamiliar repos.
- **Auto-accept edits**: file edits proceed, commands still ask.
- **Plan mode**: Claude can only read and propose; nothing is modified. Start anything
  non-trivial here ([03-effective-workflows.md](03-effective-workflows.md)).
- `--dangerously-skip-permissions` (YOLO mode): only in containers/sandboxes you can
  afford to lose; never on a machine with credentials you care about.

Grant standing permissions deliberately via `/permissions` or `.claude/settings.json`
(e.g. allow `npm test` always) instead of clicking "always allow" on everything.

## Everyday commands worth knowing

| Command | What it does |
|---|---|
| `/help` | list commands |
| `/clear` | wipe context between unrelated tasks (do this often) |
| `/compact` | summarize the conversation to reclaim context |
| `/resume` | reopen a previous session |
| `/model` | switch model (Opus for hard problems, Sonnet default, Haiku for cheap chores) |
| `/permissions` | manage standing allow/deny rules |
| `!cmd` | run a shell command yourself, output lands in context |
| `#` prefix | quickly append a note to CLAUDE.md |

## Habits that separate strong users from frustrated ones

- **Be specific like you would with a new senior hire**: "fix the login bug" vs. "login
  fails with 500 after the session-timeout change; repro: sign in, wait 30 min, refresh.
  Suspect `session.ts`. Write a failing test first."
- **Give Claude a way to verify itself** — a test command, a repro script, a screenshot
  target. Quality jumps when Claude can check its own work.
- **Interrupt early.** If the first tool calls are heading the wrong way, `Esc` and
  redirect; don't let a wrong plan run to completion and then complain.
- **Course-correct the prompt, not just the code.** If Claude keeps making the same
  mistake in a repo, the fix belongs in CLAUDE.md.

Official docs: [code.claude.com/docs](https://code.claude.com/docs) ·
[Anthropic's best-practices essay](https://www.anthropic.com/engineering/claude-code-best-practices)
