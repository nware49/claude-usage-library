# Effective Claude Code workflows

The difference between "it flailed" and "it nailed it" is usually workflow, not model.
These are the patterns that consistently work.

## Explore → Plan → Code → Verify (the default for non-trivial work)

1. **Explore**: have Claude read the relevant code *without writing yet*: "Read the auth
   module and the failing test. Don't change anything — tell me what you find."
2. **Plan**: enter plan mode (`Shift+Tab`) or ask for a plan explicitly: "Make a plan for
   the fix. Think hard about edge cases." Review it — this is the cheapest moment to
   catch a wrong direction. Challenge anything vague.
3. **Code**: approve the plan and let Claude implement, verifying pieces as it goes.
4. **Verify**: require proof, not claims — run the tests, run the app, show output. Then
   commit.

Skipping straight to "code" is fine for small, well-scoped changes; for anything touching
multiple files, the 2 minutes of plan review pays for itself many times over.

## Test-driven development (exceptionally effective with agents)

1. Ask Claude to write failing tests from the spec first. Be explicit that this is TDD so
   it doesn't create mock implementations.
2. Confirm the tests fail. Commit them.
3. Ask Claude to implement *until the tests pass, without touching the tests*.
4. Have it verify the implementation isn't overfitting (ask it to review, or use a
   fresh session/subagent as reviewer).

Agents iterate best against a concrete target; tests are the best target there is.
Screenshots work the same way for UI: give a mock, let Claude implement → screenshot →
compare → iterate.

## Checkpoint aggressively

- Commit at every green state; small commits make `git revert` your undo button.
- `Esc` to interrupt the moment direction drifts; double-`Esc` to jump back in history
  and edit an earlier prompt; `/rewind` to restore code/conversation checkpoints.
- When a session has argued itself into a corner, don't negotiate — revert the mess,
  `/clear`, and restart with a better-specified prompt. A cleaner prompt on a clean tree
  beats ten corrective follow-ups.

## Fix the inputs, not just the output

When Claude does the wrong thing, one of these was missing — fix that, then retry:

- Context it couldn't know → add to the prompt or CLAUDE.md.
- A verification loop → give it the test/repro command.
- Scope discipline → say what NOT to change ("do not modify the public API").

## Good prompt patterns for coding tasks

- Reference exact files/symbols: "in `src/api/session.ts`, `refreshToken()`".
- Include the failing output verbatim, not a paraphrase of it.
- State done-criteria: "done = `pnpm test auth` passes and lint is clean".
- For bugs: repro steps → expected → actual → suspicion. Then "find the root cause before
  proposing a fix" — this single line prevents most symptom-patching.

Official docs: [common workflows](https://code.claude.com/docs/en/common-workflows)
