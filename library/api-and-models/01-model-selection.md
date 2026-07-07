# Model selection

Choosing the right model per task is the easiest 5–10x cost lever that costs nothing in
quality — because most tasks don't need the biggest model.

## The current family (check docs for latest)

| Tier | Models | Reach for it when |
|---|---|---|
| Frontier | Claude Fable 5 (Mythos-class), Opus 4.x | hardest reasoning, architecture, subtle debugging, long autonomous agent runs, final-quality writing |
| Workhorse | Sonnet 5 / Sonnet 4.x | day-to-day coding, agents, analysis — the default |
| Fast/cheap | Haiku 4.5 | classification, extraction, routing, high-volume pipelines, subagent chores |

Always check [docs.claude.com — models overview](https://docs.claude.com/en/docs/about-claude/models/overview)
for current IDs and pricing; use dated model IDs in production (not `-latest` aliases) so
behavior doesn't shift under you.

## How to decide

- **Start with the workhorse, escalate on evidence.** If Sonnet-class output needs no
  correction, the frontier model was wasted spend. If you're repeatedly correcting it,
  escalate — your time is the real cost.
- **Route by task, not by project.** A pipeline can use Haiku to classify/filter, Sonnet
  to draft, and a frontier model to judge the hard 5%. This "cheap first pass + expensive
  escalation" pattern routinely cuts cost 80%+ at equal quality.
- **Latency matters?** Haiku for interactive UX (autocomplete, live triage); thinking
  budgets off for simple calls.
- **Agents**: the planner/orchestrator benefits from the strongest model; tool-executing
  workers are often fine one tier down (in Claude Code: subagents on cheaper models).

## Evaluate, don't vibe

When choosing between models for a production workload, build a 20-case eval from real
inputs and compare outputs side by side. An afternoon of eval beats months of "it feels
better." Re-run the eval when a new model version ships — upgrades are frequent and
usually strict improvements per dollar.

## Cost mechanics worth knowing

- Output tokens cost ~5x input; verbose formats are expensive at scale. Constrain output
  length in the prompt.
- Prompt caching ([02-prompt-caching.md](02-prompt-caching.md)) and the Batches API (50%
  off for async work) stack with model choice.
- Extended thinking bills thinking tokens as output — budget it per task class, not
  globally.
