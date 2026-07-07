# Session feedback rubric

Criteria for reviewing a user-submitted Claude session (chat, Claude Code, or API
transcript). Used by the automated feedback tool (`accumulator feedback`) and by human
reviewers. Score each dimension mentally, then build feedback around the 3–5 lowest
scores with the highest impact — not every dimension every time.

## 1. Task specification

- Did the first message state the goal, constraints, and definition of done?
- Could a competent stranger execute from that prompt alone?
- Were audience/format/length stated for writing tasks; repro/expected/actual for bugs?
- Red flags: "fix it", "make it better", goals revealed incrementally across ten turns.
  → cite `library/prompting/01-fundamentals.md`

## 2. Context provisioning

- Did the user supply the relevant material (code, docs, data) rather than making Claude
  guess? Was it structured (tags, labeled blocks) or pasted as an undifferentiated wall?
- Was irrelevant bulk included that diluted the window?
- In Claude Code: does the project have a CLAUDE.md doing this job automatically?
  → cite `library/prompting/02-structure-and-xml-tags.md`,
    `library/claude-code/02-claude-md-memory.md`

## 3. Workflow shape (agentic sessions)

- Non-trivial work: was there an explore/plan phase before code, or straight to edits?
- Were verification loops present (tests, screenshots, run output) or did the user accept
  claims of success?
- Checkpoints: commits at green states, interrupts when direction drifted, restart
  instead of ten corrective follow-ups?
  → cite `library/claude-code/03-effective-workflows.md`

## 4. Iteration quality

- When output missed, did the user diagnose the missing instruction, or just express
  displeasure ("no, try again")?
- Did corrections converge (each follow-up more specific) or thrash?
- Reusable prompts: edited and rerun, or endlessly patched downstream?
  → cite `library/prompting/01-fundamentals.md`

## 5. Capability leverage

- Right model for the task? Thinking enabled for hard reasoning; cheap model for chores?
- Missed force-multipliers: examples for format-critical output, role/system prompt for
  recurring persona, plan mode, subagents for big searches, skills/commands for repeated
  procedures, hooks for "always do X"?
  → cite `library/prompting/03-examples-and-few-shot.md`,
    `library/prompting/04-chain-of-thought-and-extended-thinking.md`,
    `library/claude-code/04-skills-hooks-slash-commands.md`,
    `library/api-and-models/01-model-selection.md`

## 6. Context & cost hygiene

- One task per session, or three tasks tangled in one window?
- Long session: any /clear, /compact at boundaries, externalized state (PLAN.md)?
- Signs of context rot tolerated (Claude forgetting decisions, re-reading files) without
  intervention?
  → cite `library/claude-code/07-context-and-cost-management.md`

## 7. Trust calibration

- Did the user verify high-stakes outputs (facts, citations, security-relevant code)?
- Conversely: needless re-litigation of things Claude verifiably got right (wasted turns)?
- Any credentials/secrets pasted into the session that shouldn't have been?

## Feedback quality bar

- Every recommendation cites a library doc by path and anchors to a quoted moment from
  the session.
- Lead with what worked (genuine, specific), then the top 3–5 opportunities *ordered by
  impact*, each with a concrete rewrite/redo the user could apply immediately.
- Rewrite at least one of the user's actual prompts as a worked example.
- Tone: coach, not judge. The user shipped something; help them ship faster next time.
