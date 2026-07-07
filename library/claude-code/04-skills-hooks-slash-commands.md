# Skills, hooks, and slash commands

Three ways to make Claude Code *yours*: package repeated instructions (skills/commands),
and automate the things Claude shouldn't have to remember (hooks).

## Custom slash commands / skills

Any prompt you've typed three times should become a command. Drop a markdown file in
`.claude/commands/` (project) or `~/.claude/commands/` (personal):

```markdown
<!-- .claude/commands/fix-issue.md -->
Find and fix GitHub issue $ARGUMENTS.
1. Read the issue and understand it.
2. Locate the relevant code and root cause.
3. Fix, add a regression test, verify all tests pass.
4. Commit with a message referencing the issue.
```

Invoke with `/fix-issue 1234`. `$ARGUMENTS` receives whatever follows the command.

**Skills** are the richer evolution: a directory (`.claude/skills/<name>/SKILL.md`) whose
frontmatter describes *when* the skill applies, with optional supporting files and
scripts. Claude loads a skill's details only when relevant, so a large skill library
costs almost nothing until used. Use skills for procedures with reference material
(deploy runbooks, report formats, domain checklists); use plain commands for one-file
prompts.

Good candidates: PR review checklist, release procedure, "write a migration", weekly
report format, project-specific debugging playbooks.

## Hooks

Hooks are shell commands the *harness* runs at lifecycle events — guaranteed, unlike
instructions, which are merely probable. Configure in settings or via `/hooks`.

| Event | Typical use |
|---|---|
| `PreToolUse` | block dangerous commands, require approval for paths |
| `PostToolUse` | auto-run formatter/linter after every file edit |
| `UserPromptSubmit` | inject context (current ticket, env status) into each prompt |
| `Stop` | notify when Claude finishes; verify tests before allowing "done" |
| `SessionStart` | load environment, start services |

The classic first hook — format on every edit:

```json
{"hooks": {"PostToolUse": [{"matcher": "Edit|Write",
  "hooks": [{"type": "command", "command": "npx prettier --write \"$CLAUDE_FILE_PATHS\""}]}]}}
```

Rule of thumb: **if you'd put "always do X after Y" in CLAUDE.md, consider a hook
instead** — instructions drift; hooks don't.

## Output styles & subscriptions

- `/statusline` customizes the status bar (branch, cost, model).
- Plugins can bundle commands+skills+hooks+MCP servers for a team — one install,
  consistent tooling.

Official docs: [skills](https://code.claude.com/docs/en/skills) ·
[hooks](https://code.claude.com/docs/en/hooks-guide) ·
[slash commands](https://code.claude.com/docs/en/slash-commands)
