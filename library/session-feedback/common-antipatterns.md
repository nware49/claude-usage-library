# Common antipatterns

Frequently seen session mistakes, their symptoms, and the fix. Cite these in feedback
when the pattern matches.

## The vague opener
**Looks like**: "can you fix the bug" / "make this better" as the entire first message.
**Symptom**: Claude asks clarifying questions or guesses wrong; user spends five turns
supplying information that belonged in turn one.
**Fix**: goal + constraints + material + definition of done in the first message.
(`library/prompting/01-fundamentals.md`)

## The wall of paste
**Looks like**: 300 lines of logs/code/email dumped with instructions buried somewhere
inside.
**Symptom**: Claude addresses the wrong part or mistakes data for instructions.
**Fix**: wrap material in labeled tags, instructions at the end, question last.
(`library/prompting/02-structure-and-xml-tags.md`)

## "No, try again"
**Looks like**: repeated dissatisfaction without new information — "that's not right",
"try again", "you're not getting it".
**Symptom**: outputs orbit the same wrong answer; frustration compounds.
**Fix**: every retry must add signal — what specifically is wrong, an example of right.
If two corrections haven't converged, rewrite the original prompt and restart.
(`library/prompting/01-fundamentals.md`)

## Straight-to-code on a big change
**Looks like**: "implement feature X" and edits begin immediately across many files.
**Symptom**: architecture surprises at the end; large diffs reverted.
**Fix**: explore → plan → review plan → code. Plan mode exists for this.
(`library/claude-code/03-effective-workflows.md`)

## Trusting "done"
**Looks like**: Claude says tests pass / code works; user accepts without seeing output.
**Symptom**: broken code merged; trust in the tool erodes for the wrong reason.
**Fix**: demand the verification output — run tests, show results. Give Claude the means
to verify itself and it will. (`library/claude-code/03-effective-workflows.md`)

## The thousand-turn session
**Looks like**: one conversation spanning three features, a debugging saga, and lunch.
**Symptom**: Claude forgets early decisions, re-reads files, quality sags, cost climbs.
**Fix**: one task per session; /clear between; externalize durable state to files.
(`library/claude-code/07-context-and-cost-management.md`)

## Format by vibes
**Looks like**: output feeds a parser/next step, but format is described loosely in prose.
**Symptom**: intermittent parse failures; downstream breakage.
**Fix**: exact example of desired output + edge rules; for API, forced tool call or
structured outputs. (`library/api-and-models/04-structured-output.md`)

## Frontier model for everything (or budget model for everything)
**Looks like**: every trivial chore on the most expensive model, or hard architecture on
the cheapest, judged "AI can't do this".
**Symptom**: needless spend, or needless disappointment.
**Fix**: route by task; escalate on evidence. (`library/api-and-models/01-model-selection.md`)

## Same correction every session
**Looks like**: user re-teaches the same convention ("we use pnpm!") every single session.
**Symptom**: groundhog-day sessions; wasted turns.
**Fix**: put it in CLAUDE.md the second time it happens (`#` shortcut exists for this);
"always do X after Y" belongs in a hook. (`library/claude-code/02-claude-md-memory.md`,
`library/claude-code/04-skills-hooks-slash-commands.md`)

## Secrets in the transcript
**Looks like**: API keys, prod credentials, customer data pasted directly into a session.
**Symptom**: secrets in history/logs; compliance risk.
**Fix**: redact before pasting; use env vars and permissioned tools instead of inline
credentials.
