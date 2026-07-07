# Long-context strategies

Claude handles very large contexts (200K tokens standard; 1M in beta on recent Sonnet
models), but *how* you fill the window changes result quality more than most people
expect.

## Placement rules

1. **Documents first, question last.** Put your ~20K+ tokens of material at the top and
   the actual ask at the very end. This alone can improve response quality by up to ~30%
   in Anthropic's long-context testing.
2. **Instructions that must never be violated go in the system prompt**, not the middle
   of a document pile — mid-context instructions are the easiest to lose.

## Ground the answer in quotes

For long-document Q&A or analysis, ask Claude to **extract relevant quotes first, then
answer using only those quotes**:

```
First, find the passages from the documents most relevant to the question and copy them
into <quotes> tags with their document index. Then answer in <answer> tags, citing the
quotes.
```

This cuts through the "lost in the middle" failure mode and makes hallucinated citations
obvious — a fake quote is easy to check; a fake paraphrase isn't.

## Structure the pile

- Wrap each document in indexed `<document>` tags with `<source>` metadata
  (see [02-structure-and-xml-tags.md](02-structure-and-xml-tags.md)).
- Delete what doesn't matter. "It fits" is not a reason to include it: irrelevant
  material dilutes attention and costs money. Filter before you stuff.
- For recurring workloads over the same corpus, put the corpus in a cached prefix
  ([../api-and-models/02-prompt-caching.md](../api-and-models/02-prompt-caching.md)) and
  vary only the question.

## Know when not to use long context

- If you're repeatedly asking small questions of a huge corpus, retrieval (search →
  include only hits) is faster, cheaper, and usually more accurate than resending
  everything.
- In conversations, context accumulates: old tool results and dead-ends degrade later
  answers. Summarize-and-restart beats pushing to the limit (in Claude Code:
  [../claude-code/07-context-and-cost-management.md](../claude-code/07-context-and-cost-management.md)).
- Past ~all-of-it-at-once scale, chain the work: map (per-chunk extraction) → reduce
  (synthesis over extractions).

Official guide: [long context tips](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/long-context-tips)
