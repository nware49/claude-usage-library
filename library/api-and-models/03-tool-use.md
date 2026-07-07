# Tool use

Tool use (function calling) lets Claude decide to invoke functions you define. The
quality of your tool *definitions* affects results as much as the prompt — often more in
agent loops.

## Write tool descriptions like documentation

The description is what Claude reasons over when choosing and invoking tools. Extremely
detailed descriptions are the single biggest lever:

- What the tool does, when to use it (and when *not* to), what each parameter means,
  what the output looks like, and known limitations/edge cases.
- 3–4 sentences minimum for anything non-trivial. "Gets user data" is a bug.
- Name tools by intent (`search_orders_by_customer`) not implementation (`query_db_2`).

```json
{
  "name": "get_customer_orders",
  "description": "Returns a customer's orders, newest first. Use when the user asks about order history, status, or totals for a specific known customer. Requires the internal customer_id (resolve emails via lookup_customer first). Returns at most 50 orders; paginate with the cursor field for more. Does NOT include refund details — use get_refunds for that.",
  ...
}
```

## Design principles

- **Few, composable, unambiguous.** Overlapping tools (`search_users` vs `find_user`)
  force coin-flips. Merge or sharply distinguish them.
- **Return errors as messages, not exceptions.** A tool result of "date must be
  YYYY-MM-DD, got '3/4/25'" lets Claude self-correct on the next call; opaque failures
  end the loop. Design outputs to be *read by a model*: concise, labeled, no giant blobs.
- **Constrain inputs in the schema** (enums, formats, required fields) — schema beats
  prose for validation, and prose beats schema for judgment.
- **Token-efficient outputs**: return only fields the model needs; a 40KB JSON blob per
  call destroys agent context fast.

## Control flow you should know

- `tool_choice`: `auto` (default), `any` (must use some tool), or force a specific tool —
  forcing is the reliable way to get exactly one structured extraction call.
- **Parallel tool use**: Claude can emit several independent calls in one turn; make sure
  your executor handles a list, and return one result block per call.
- Agent loop = while(tool calls) { execute, append results }; cap iterations and audit
  transcripts of failed runs — most agent bugs are visible in the transcript as a
  misleading tool description or an unreadable result.

## Testing

Unit-test your tools like any API, then integration-test with the model: a small eval of
realistic tasks, checking that the right tool gets called with the right arguments. When
a call goes wrong, fix the description first, the prompt second.

Official docs: [tool use](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview)
