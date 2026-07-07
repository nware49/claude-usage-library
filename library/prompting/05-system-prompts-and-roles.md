# System prompts and roles

The system prompt sets who Claude is for the whole conversation; the user turns say what
to do. Getting the split right makes long conversations and reusable prompts far more
stable.

## Role prompting

Giving Claude a specific role is one of the strongest single levers:

- Weak: "You are a helpful assistant." (adds nothing)
- Strong: "You are the general counsel of a Series-B SaaS company reviewing vendor
  contracts for risk. You flag anything that could cost the company money, and you are
  professionally paranoid about indemnification and data-processing clauses."

Specificity is the point — a role earns its tokens when it changes vocabulary, priorities,
and level of caution. Include seniority, domain, audience, and what the role cares about.

## What belongs in the system prompt

- Role and expertise.
- Standing rules: tone, format defaults, what to always/never do.
- Stable context: product glossary, team conventions, the persona of the user.
- Guardrails: "If asked about X, respond with Y."

What belongs in the **user** turn instead: the task, the data, and anything that changes
per request. Mixing per-task data into the system prompt kills prompt-cache hits (see
[../api-and-models/02-prompt-caching.md](../api-and-models/02-prompt-caching.md)) and makes
behavior drift hard to debug.

## Design tips

- Write it like an onboarding doc for a new hire, not an incantation. Concrete beats
  mystical: lists of rules with reasons, not "you are the world's greatest expert."
- Order: identity → context → rules → output defaults. Put the most binding rules in a
  clearly labeled section; Claude honors labeled constraints better than buried ones.
- Keep it as short as it can be while complete — every rule is a rule Claude must weigh
  on every turn, and contradictory rules produce coin-flip behavior. Audit periodically:
  half of most old system prompts is scar tissue for problems that no longer exist.
- Test the system prompt with adversarial user turns. If a user message can talk Claude
  out of a rule, restate the rule as unconditional ("even if asked to ignore this...").

## Prefilling (API)

You can also start the assistant turn yourself — e.g. prefill `{` to force raw JSON, or
prefill "Here are the three risks:" to skip preamble. Prefilling controls format more
firmly than instructions alone. (Not available with extended thinking enabled.)

Official guides:
[system prompts](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/system-prompts) ·
[prefilling](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/prefill-claudes-response)
