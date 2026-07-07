# Chain of thought and extended thinking

Giving Claude room to reason before answering improves accuracy on anything with steps:
math, logic, analysis, multi-constraint writing, debugging.

## Basic chain of thought

The cheapest version is one line: *"Think step-by-step before answering."* Better is
**guided** chain of thought — name the steps:

```
Before recommending, work through:
1. What does the client's current allocation imply about risk tolerance?
2. How does each option score against that tolerance?
3. What are the tax implications of switching?
Then give your recommendation.
```

Separate thinking from the deliverable so you can parse or hide it:

```
Work through your reasoning in <thinking> tags, then give the final answer in <answer> tags.
```

Key rule: **the thinking must be output to count.** Asking Claude to "think silently"
does nothing — reasoning only helps when it's actually generated.

## Extended thinking (API / apps)

Claude models support native extended thinking: the model produces an internal thinking
block before its response.

- **API**: enable `thinking` with a `budget_tokens` allowance. Start around 1024–4096 for
  moderately hard problems; go higher for competition-level math/analysis. Treat the
  budget like any other knob: measure quality vs. cost.
- **Claude apps**: extended thinking is a toggle in the model/feature menu.
- **Claude Code**: thinking is enabled by default (Tab toggles it).

## When it helps — and when it doesn't

Worth it: multi-step reasoning, planning, tricky refactors, evaluating trade-offs,
following long instruction lists. Not worth it: lookups, reformatting, simple extraction,
casual chat — you pay latency and tokens for no gain.

With extended thinking enabled, prompt *high-level* first ("think deeply about this
problem") rather than micro-prescribing steps — the model plans well on its own; overly
prescriptive step lists can constrain it. Guided steps matter more when thinking is off.

## Don'ts

- Don't ask for the answer *first* and reasoning after — post-hoc rationalization doesn't
  improve the answer. Reason first, answer last.
- Don't use the thinking text as a guaranteed window into the model's process — treat it
  as a working scratchpad, useful for debugging prompts, not as ground truth.

Official guides:
[chain of thought](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/chain-of-thought) ·
[extended thinking](https://docs.claude.com/en/docs/build-with-claude/extended-thinking)
