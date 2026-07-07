# Structure and XML tags

Claude is trained to pay attention to structure. Structured prompts fail less, especially
as they grow.

## Separate instructions from data

The most important structural habit: never let Claude guess where your instructions end
and the material begins. Wrap inputs in XML tags:

```
Summarize the customer feedback below for the product team.

<feedback>
{{FEEDBACK_TEXT}}
</feedback>
```

This prevents two failure modes: instructions leaking into the data (Claude summarizes
your instructions too) and data leaking into instructions (a sentence inside the feedback
that looks like a command gets obeyed — the root of many prompt-injection surprises).

## Use tags for every distinct block

There is no fixed schema — invent tag names that describe the content and stay
consistent:

```
<context>     background the model needs
<document>    source material (add attributes: <document title="Q3 report">)
<examples>    few-shot examples, each in <example>
<instructions> the numbered task steps
<output_format> exact shape of the response
```

Referencing tags by name in instructions works well: "Using the contract in
<contract> tags, list the risks the clauses in <concerns> raise."

## Multiple documents

Give each document an index and metadata so Claude can cite them:

```
<documents>
  <document index="1">
    <source>quarterly_report.pdf</source>
    <content>...</content>
  </document>
  <document index="2">...</document>
</documents>
```

Then ask for citations by index. This is the pattern behind reliable multi-doc analysis.

## Structure the output too

Ask Claude to reply inside tags when you'll parse the response, e.g. "Put your analysis
in <analysis> tags and the final rewrite in <rewrite> tags." Extraction becomes a regex
instead of a judgment call, and it also cleanly separates reasoning from deliverable.

## Ordering matters

For long prompts, put large documents **at the top** and the instructions/question **at
the end**. Queries at the end of a long-context prompt measurably outperform queries at
the start (see [06-long-context-strategies.md](06-long-context-strategies.md)).

Official guide: [docs.claude.com — use XML tags](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags)
