# Examples and few-shot prompting

Examples are the most reliable way to communicate format, tone, and edge-case handling —
often worth more than paragraphs of description. 3–5 well-chosen examples typically beat
any amount of prose.

## When to use examples

- **Format is hard to describe**: exact output shape, tone of voice, level of detail.
- **The task has conventions**: how you label things, house style, what to skip.
- **Edge cases matter**: show one — a tricky input handled correctly teaches the rule.
- Skip examples when the task is trivially clear, or when you *want* variety (examples
  anchor hard; Claude will mirror them closely).

## How to choose them

- **Relevant**: mirror your real inputs, including their messiness.
- **Diverse**: cover the variations Claude will face — one happy path, one edge case, one
  "reject/empty" case if that's a valid output. Redundant examples add tokens, not signal.
- **Correct**: Claude will faithfully reproduce mistakes in your examples, including
  subtle ones (trailing commas, wrong labels). Proofread them as carefully as code.

## Formatting

Wrap them so they can't be confused with the live input:

```
<examples>
<example>
<input>Order arrived broken, want refund</input>
<output>{"category": "refund", "sentiment": "negative", "priority": "high"}</output>
</example>
<example>
<input>Love the product!!</input>
<output>{"category": "praise", "sentiment": "positive", "priority": "low"}</output>
</example>
</examples>
```

Keep example inputs and the real input in the same shape — if examples show one-line
inputs and the real input is three paragraphs, the mapping weakens.

## Pitfalls

- **Anchoring**: numbers, names, and lengths in examples bleed into outputs. If every
  example summary is two sentences, all outputs will be two sentences.
- **Contradicting the instructions**: when prose says "be concise" and examples are
  verbose, examples usually win. Audit for agreement.
- **Unbalanced classes**: in classification, if 4 of 5 examples are label A, expect a
  bias toward A. Balance them, or state the base rates.

Official guide: [docs.claude.com — use examples](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/multishot-prompting)
