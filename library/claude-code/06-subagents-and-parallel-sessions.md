# Subagents and parallel sessions

Two multipliers: delegating within a session (subagents) and running independent sessions
side by side (worktrees, remote sessions).

## Subagents

A subagent is a separate Claude instance with its own context window that performs a task
and returns only its conclusion. Claude Code uses them automatically for big searches;
you can also direct it: "use a subagent to audit every call site of this function."

Why they matter — **context isolation**:

- A subagent can burn 100K tokens reading files; your main session receives a 500-token
  answer. The exploration never pollutes the primary context.
- Verification is more honest from a fresh context: a subagent reviewing "someone's"
  diff has no attachment to the plan that produced it.

Custom subagents live in `.claude/agents/*.md` with their own system prompt, allowed
tools, and optionally a cheaper model. Useful stable: a read-only `code-reviewer`, a
`test-runner` that runs suites and reports failures tersely, a `researcher` limited to
read/search tools.

When *not* to delegate: tasks needing the full conversation history, or trivial lookups
where spawn overhead exceeds the work.

## Parallel sessions with git worktrees

Independent tasks shouldn't share one session — or one checkout. Worktrees give each
session its own working directory on its own branch, same repo:

```bash
git worktree add ../proj-feature-a feature-a
cd ../proj-feature-a && claude   # session 1
# new terminal:
git worktree add ../proj-bugfix-b bugfix-b
cd ../proj-bugfix-b && claude    # session 2
```

Rules of thumb:

- One session = one task = one branch. Don't multiplex unrelated tasks in a single
  conversation; context from task A degrades task B.
- 2–4 parallel sessions is the practical ceiling for a human reviewer — beyond that,
  *your* review attention becomes the bottleneck, and unreviewed agent output is debt.
- Merge frequently; long-lived parallel branches recreate all the classic merge pain,
  just faster.

## Remote / background sessions

Claude Code on the web runs sessions in cloud sandboxes — good for kicking off longer
autonomous tasks (large refactors, dependency upgrades) that you check on later, each
isolated with its own branch. The `&` background pattern and headless `claude -p` serve
the same role locally and in CI.

Official docs: [subagents](https://code.claude.com/docs/en/sub-agents) ·
[common workflows](https://code.claude.com/docs/en/common-workflows)
