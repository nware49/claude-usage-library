# Prompt caching

Prompt caching lets repeated prefixes of your prompt be served from cache: cached reads
cost ~10% of normal input tokens and cut latency dramatically. For any workload that
reuses a large prompt (system prompt, tool definitions, documents, few-shot examples),
it's the biggest single cost win available.

## How it works

- You mark cache breakpoints with `cache_control: {"type": "ephemeral"}` on content
  blocks. Everything *up to and including* that block becomes a cacheable prefix.
- Cache entries live ~5 minutes (refreshed on each hit); a 1-hour TTL is available at a
  higher write price for spiky traffic.
- Writes cost ~25% *more* than normal input; reads cost ~90% *less*. Break-even is the
  second use within the TTL — after that it's nearly free context.
- Minimum cacheable prefix: 1024 tokens on most models (2048 on some smaller ones).

## Structure prompts cache-first

Order content from most stable to most volatile:

```
[system prompt]          ← stable: cache
[tool definitions]       ← stable: cache
[library / documents]    ← stable per corpus: cache breakpoint here
[conversation history]   ← grows: optional rolling breakpoint
[current user question]  ← volatile: never cached
```

The classic mistake that silently zeroes your hit rate: injecting anything volatile —
a timestamp, request ID, user name — *above* stable content. One changed token
invalidates the entire prefix from that point on. Timestamps go at the bottom, or nowhere.

## Where it pays most

- **Agents and chatbots**: long system prompt + tools resent every turn → cache them.
  (Claude Code and the Agent SDK do this automatically.)
- **Document Q&A**: cache the corpus once, ask many questions against it.
- **High-volume pipelines**: cache instruction+examples prefix; pay per-item tokens only
  for the item.

## Verify it's working

The API response's `usage` block reports `cache_creation_input_tokens` and
`cache_read_input_tokens`. If reads stay zero in steady state, your prefix is churning —
diff two consecutive requests to find the unstable token. Monitor hit rate in production;
a deploy that reorders prompt blocks can quietly triple your bill.

Official docs: [prompt caching](https://docs.claude.com/en/docs/build-with-claude/prompt-caching)
