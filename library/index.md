# Library index

A map of everything here. Docs are ordered roughly from fundamentals to advanced within
each section.

## Prompting

| Doc | Covers |
|---|---|
| [prompting/01-fundamentals.md](prompting/01-fundamentals.md) | Clarity, context, explicit instructions, iteration |
| [prompting/02-structure-and-xml-tags.md](prompting/02-structure-and-xml-tags.md) | Structuring prompts, XML tags, separating data from instructions |
| [prompting/03-examples-and-few-shot.md](prompting/03-examples-and-few-shot.md) | Multishot prompting, choosing and formatting examples |
| [prompting/04-chain-of-thought-and-extended-thinking.md](prompting/04-chain-of-thought-and-extended-thinking.md) | Letting Claude think, extended thinking, when it helps |
| [prompting/05-system-prompts-and-roles.md](prompting/05-system-prompts-and-roles.md) | Role prompting, system prompt design |
| [prompting/06-long-context-strategies.md](prompting/06-long-context-strategies.md) | Big documents, ordering, quoting-first, retrieval habits |

## Claude Code

| Doc | Covers |
|---|---|
| [claude-code/01-getting-started.md](claude-code/01-getting-started.md) | Install, permission modes, core commands, first-session habits |
| [claude-code/02-claude-md-memory.md](claude-code/02-claude-md-memory.md) | CLAUDE.md files: what belongs, what doesn't, hierarchy |
| [claude-code/03-effective-workflows.md](claude-code/03-effective-workflows.md) | Plan mode, explore→plan→code→verify, TDD, checkpoints |
| [claude-code/04-skills-hooks-slash-commands.md](claude-code/04-skills-hooks-slash-commands.md) | Custom skills/commands, hooks for automation |
| [claude-code/05-mcp-and-tools.md](claude-code/05-mcp-and-tools.md) | MCP servers, permissions, tool hygiene |
| [claude-code/06-subagents-and-parallel-sessions.md](claude-code/06-subagents-and-parallel-sessions.md) | Subagents, worktrees, parallelizing work |
| [claude-code/07-context-and-cost-management.md](claude-code/07-context-and-cost-management.md) | /compact, /clear, context budgets, model choice per task |

## API & models

| Doc | Covers |
|---|---|
| [api-and-models/01-model-selection.md](api-and-models/01-model-selection.md) | Picking a model per task; cost/latency/capability trade-offs |
| [api-and-models/02-prompt-caching.md](api-and-models/02-prompt-caching.md) | Cache breakpoints, TTL, structuring prompts for cache hits |
| [api-and-models/03-tool-use.md](api-and-models/03-tool-use.md) | Tool definitions, descriptions, parallel tool calls |
| [api-and-models/04-structured-output.md](api-and-models/04-structured-output.md) | Getting reliable JSON/formats out of Claude |

## Tips (auto-distilled)

| Doc | Covers |
|---|---|
| [tips/README.md](tips/README.md) | How the distilled-tips feed works |
| `tips/distilled/YYYY-MM.md` | Durable tips extracted daily from the news pipeline |

## Session feedback

| Doc | Covers |
|---|---|
| [session-feedback/rubric.md](session-feedback/rubric.md) | Criteria used when reviewing a submitted session |
| [session-feedback/common-antipatterns.md](session-feedback/common-antipatterns.md) | Frequent mistakes and their fixes, for citation in feedback |
