# Distilled tips

`distilled/YYYY-MM.md` files are appended automatically by the
[claude-news-accumulator](https://github.com/nware49/claude-news-accumulator) daily
pipeline: each morning report is mined for tips that are **durable** (still useful in six
months) and **new** (not already recorded that month), and they land here with dated
sections and source links.

## Maintenance

- These files are machine-appended — don't hand-edit an entry's wording mid-month unless
  it's wrong (the distiller checks against existing text to avoid duplicates).
- **Promote** tips that prove out: move the substance into the relevant curated doc
  (`prompting/`, `claude-code/`, `api-and-models/`) and leave the dated entry in place as
  the historical record.
- **Prune** tips that age badly at month end.
- The session-feedback tool loads these files along with the curated docs, so recent
  community tips automatically inform user coaching.
