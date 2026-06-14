# Building Evals

`eval.md` is how a skill checks its own output. It is a list of yes/no checks the
skill grades a draft against, in a fresh subagent, looping until all pass. Good
evals turn "looks fine" into "provably meets the bar."

## Where the checks come from

Run the skill on a real, already-shipped piece so you can compare its output to
what was actually published. Ask the user what makes an output good or bad. Every
recurring failure and every stated criterion becomes a check.

## How to write checks

- One check, one yes/no question. Split "clear and concise" into two checks.
- Observable, not vibes. "Every section has a heading" beats "well organized."
- Group by category (Structure, Accuracy, Tone, Formatting) so failures cluster.
- Phrase so YES is always the passing answer. Avoid double negatives.
- Cover the failures you actually saw, not hypothetical ones. Add more as they
  appear.

## Format

```
## Structure
- [ ] Does the output open with a one-line summary?
- [ ] Is every claim backed by a cited source?

## Tone
- [ ] Is it free of AI-slop wording, like em-dashes?
```

## The grading loop

1. Editor drafts.
2. Fresh subagent sees only the draft plus `eval.md`, returns pass/fail per check.
3. Fix every fail.
4. Re-grade in a new subagent.
5. Repeat until all pass.

Editor and grader never share a context window, so the grade reflects the output
itself, not the conversation that produced it. See `references/using-subagents.md`.

## Keep evals lean

- A check that's always ambiguous is badly written. Rewrite it or drop it.
- `eval.md` holds content rules the output must meet. Lessons about improving the
  skill itself go in `memory.md`, not here.
