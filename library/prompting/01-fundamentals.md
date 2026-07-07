# Prompting fundamentals

The single highest-leverage skill for improving Claude output. Most disappointing results
trace back to a prompt that a careful human colleague also couldn't have executed well.

## The golden rule

**Show your prompt to a colleague with no context. If they'd be confused about what you
want, Claude will be too.** Claude can't read your mind, your screen, or your history —
everything it knows about your task is in the prompt.

## Be explicit

- State the task, the audience, the format, and the constraints. "Summarize this" is
  worse than "Summarize this for an exec who has 30 seconds; 3 bullets max; lead with the
  decision needed."
- Say what to do, not only what to avoid. "Respond in flowing prose" beats "don't use
  bullet points" — negative-only instructions leave the target undefined.
- Quantify when you can: "under 200 words", "exactly 5 options", "top 3 by revenue".
- If output will be fed to a machine (parser, script, another prompt), say so — Claude
  will drop the pleasantries and match the contract.

## Provide context and motivation

Claude generalizes better when it knows *why*. "Never use markdown" obeyed blindly can
misfire; "the output is read aloud by a screen reader, so formatting characters are
noise" gets the behavior *and* sensible judgment in edge cases. Include:

- Who the output is for and how it will be used.
- Definitions of domain terms, internal jargon, and acronyms.
- What "good" looks like — success criteria, or a gold example (see
  [03-examples-and-few-shot.md](03-examples-and-few-shot.md)).

## Break complex tasks into steps

For multi-part work, give a numbered sequence rather than a paragraph of intertwined
asks. Claude follows ordered steps reliably; it has to infer order from prose. For truly
large tasks, chain prompts: do step 1, inspect, feed the result into step 2.

## Iterate like an engineer

Prompting is empirical. When output misses:

1. Diagnose *which instruction* was missing or ambiguous — don't just retry.
2. Fix the prompt, not the conversation: for reusable prompts, edit and rerun rather
   than patching with follow-ups (follow-up patches don't transfer to next time).
3. Keep a test case or two. When you edit a production prompt, rerun the cases.

## Common quick wins

- Ask for what you actually want at the end: burying the deliverable mid-prompt weakens it.
- Tell Claude it's OK to say "I don't know" — reduces confabulation on factual tasks.
- For rewrites, provide the original *and* name what's wrong with it.
- One prompt, one job. Prompts that classify *and* summarize *and* recommend interleave
  the three; split them or clearly section them.

Official guide: [docs.claude.com — prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
