# Building Memory

`memory.md` is the skill's running log of lessons that make the *skill itself*
better over time. It is how a skill stops repeating the same mistake across runs.

## What goes in it

- A fix to the method after the skill got something wrong.
- A user preference that should shape every future run.
- A blind spot the skill missed, with the adjustment that was made.

## What does not

- Define rules the output must follow. Those live in `eval.md`.
- A diary of what happened. Keep only lessons that change future behavior.
- Anything already captured. Don't restate; add information to refine the skill.

## Format

Dated, append-only, newest on top, two or three sentences per entry.

```
## 2026-06-13
The grader kept passing drafts with the call-to-action buried at the bottom.
Added a Structure check for CTA placement and now flag it while editing, not
just while grading.
```
```
## 2026-06-12
The output should use an engaging and friendly tone, more than just informative.
Do not use em-dashes, which are a telltale sign of AI-slop wording.
```

## How the skill uses it

SKILL.md reads `memory.md` at the start of a run so past lessons shape the work,
and appends a new entry at the end only when there is a real lesson or feedback 
given. No lesson, no entry.

## Keep it from rotting

- Append, don't rewrite history. The dated log is the value.
- When entries pile up, consolidate duplicates into one sharper lesson and prune
  the stale ones, keeping the date of the latest version.
- If an entry is really a permanent rule, promote it into SKILL.md or `eval.md`
  and remove it from memory. If it's a user preference or vague instruction, it 
  belongs in `memory.md`. Memory is for lessons still being learned.
