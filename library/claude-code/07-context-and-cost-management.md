# Context and cost management

Context is the scarce resource in agentic work. Managing it well is the difference
between a sharp session and a drifting, expensive one.

## Why it matters

Everything in the window — CLAUDE.md, tool outputs, old diffs, your messages — competes
for attention. As the window fills, models get measurably worse at using what's in it,
and auto-compaction at the limit throws away detail you didn't choose. Manage context
*before* the harness manages it for you.

## The core habits

- **`/clear` between unrelated tasks.** The single best habit. Task B does not benefit
  from 80K tokens of task A's tool output; it suffers from them.
- **`/compact` at natural boundaries** (after a milestone, before a new phase), not at
  the forced limit. You can steer it: `/compact keep the API design decisions and the
  list of remaining test failures`.
- **Watch the gauge**: check context usage (`/context`, status line) like a fuel gauge on
  long tasks; plan compaction/checkpoints around it.
- **Externalize state.** Have Claude keep a `PLAN.md` / `NOTES.md` with decisions and
  remaining work. Then a fresh session (or post-compact session) rehydrates from the file
  instead of relying on conversational memory. For long autonomous runs, this is the
  standard pattern: plan on disk, context stays disposable.
- **Keep exploration out of the main thread**: big searches and file surveys belong in
  subagents that return conclusions
  ([06-subagents-and-parallel-sessions.md](06-subagents-and-parallel-sessions.md)).

## Cost levers (API and Max plans alike)

1. **Model per task**: hard design/debugging → Opus-class; routine implementation →
   Sonnet; mechanical chores (renames, log spelunking, commit messages) → Haiku.
   `/model` mid-session is cheap to use, and subagents can pin cheaper models.
2. **Shorter sessions**: cost scales with resent context every turn. A bloated session
   isn't just dumber — every subsequent message pays rent on the bloat.
3. **Prompt caching** happens automatically in Claude Code; keep stable content stable
   (don't churn CLAUDE.md mid-session) to preserve cache hits.
4. **/cost** (API users) shows session spend; OpenTelemetry metrics exist for teams.

## Signs you should have managed context sooner

- Claude re-reads files it already read, or forgets a decision made 20 minutes ago.
- Answers get vaguer as the session ages; instructions from early on stop binding.
- Auto-compact fires mid-task and the session loses the thread.

When that happens: commit, have Claude write a handoff summary into a file, `/clear`,
and resume from the file. Ten minutes of hygiene beats an hour of drift.

Official docs: [costs & usage](https://code.claude.com/docs/en/costs)
