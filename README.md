# Claude Usage Library

A curated, continuously updated library of documentation on getting the most out of
Claude: prompting, Claude Code, the API, agents, and cost/context management.

This repo serves two purposes:

1. **Knowledge base for session feedback.** When a user submits a Claude session for
   review, the feedback tool in
   [claude-news-accumulator](https://github.com/nware49/claude-news-accumulator) loads this
   library as context and produces coaching that cites these documents
   (`accumulator feedback --session <transcript>`). The evaluation criteria live in
   [`library/session-feedback/rubric.md`](library/session-feedback/rubric.md).
2. **Backed-up, growing library.** The accumulator's daily pipeline distills durable tips
   from each morning report into [`library/tips/distilled/`](library/tips/distilled/) and
   pushes them here, so the library grows automatically and is always backed up on GitHub.

## Contents

Start at [`library/index.md`](library/index.md). Structure:

```
library/
├── index.md                    map of the whole library
├── prompting/                  writing effective prompts (fundamentals → advanced)
├── claude-code/                Claude Code setup, workflows, skills, agents, cost
├── api-and-models/             model selection, caching, tool use, structured output
├── tips/
│   └── distilled/              auto-appended durable tips (YYYY-MM.md, one per month)
└── session-feedback/           rubric + antipatterns used when reviewing user sessions
```

## Editing guidelines

- Curated docs (`prompting/`, `claude-code/`, `api-and-models/`, `session-feedback/`) are
  hand-maintained — edit freely; keep each doc focused and practical.
- `tips/distilled/` is machine-appended by the accumulator. Prune or promote entries into
  the curated docs when a tip proves out; note it in `CHANGELOG.md`.
- Prefer linking to official docs ([docs.claude.com](https://docs.claude.com),
  [code.claude.com/docs](https://code.claude.com/docs)) over duplicating them; these docs
  capture *judgment and practice*, not API reference.
