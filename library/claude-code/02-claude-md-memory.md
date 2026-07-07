# CLAUDE.md and memory

`CLAUDE.md` is a file Claude Code automatically pulls into context at session start — your
project's standing instructions. It is the highest-leverage configuration surface in
Claude Code: a good one improves *every* future session.

## Where it can live

| Location | Scope |
|---|---|
| `./CLAUDE.md` (repo root) | the project — commit it, share with the team |
| `./CLAUDE.local.md` | you only (gitignore it) — personal notes, local quirks |
| subdirectory `CLAUDE.md` | loaded when Claude works in that subtree — monorepo per-package rules |
| `~/.claude/CLAUDE.md` | all your sessions everywhere — global preferences |

More specific files layer on top of broader ones.

## What belongs in it

Things Claude gets wrong or must never guess:

- **Commands**: how to build, test one file, lint, run dev. Exact commands, not prose.
- **Environment surprises**: "must use pnpm", "tests need docker compose up first",
  "pyenv, not system python".
- **Code style beyond the linter**: "prefer composition over inheritance here", "no new
  dependencies without asking", "use the internal `logger`, never `console.log`".
- **Repo etiquette**: branch naming, commit format, what never to touch
  (`migrations/`, generated files).
- **Architecture pointers**: the 5 files that explain the system; where new code of each
  kind goes.

## What does NOT belong

- Anything the linter/formatter already enforces (Claude runs them; duplicating burns
  attention).
- Long API docs or file listings — Claude can read the code. Point, don't paste.
- Wishful essays ("write clean code"). Every line should change a concrete behavior.

## Keep it alive

- Press `#` during a session to append a memory the moment you notice a repeated mistake —
  that's the natural capture loop.
- Treat it like code: review diffs, prune quarterly. A bloated CLAUDE.md quietly taxes
  every request; files under ~60 lines stay sharp.
- Iterate empirically: if Claude ignores an instruction, rewrite it more concretely
  (add the exact command or a one-line example) rather than adding emphasis.

## A useful skeleton

```markdown
# Project X

## Commands
- Build: pnpm build      | Test one file: pnpm vitest run <path>
- Lint+fix: pnpm lint --fix   (run before declaring done)

## Environment
- Node 20 via nvm; postgres via `docker compose up -d db`

## Conventions
- New API routes: src/routes/, one file per resource, zod-validate inputs
- Never edit src/generated/** (regenerate: pnpm codegen)

## Gotchas
- Test DB is wiped per run; seed with pnpm seed
```

Official docs: [manage Claude's memory](https://code.claude.com/docs/en/memory)
