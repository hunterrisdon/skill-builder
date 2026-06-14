# Using Subagents

A subagent is a fresh agent with its own clean context window, spun up to do one
scoped job and report back. The parent keeps its context small and receives only
the result. Use them deliberately, not by reflex.

## When to spin one up

- **Clean-context judging.** Grading a draft against `eval.md`. The grader must
  not see the editing history, or it grades the conversation instead of the
  output.
- **Heavy or noisy work.** Reading a large file, crawling many files, long
  searches. The raw material would bloat the main context; the subagent sets out
  with a task and returns a short summary.
- **Parallel fan-out.** Several independent lookups or checks at once. Launch
  them in one batch and collect the results.
- **Isolation.** A risky or exploratory task you don't want polluting the main
  thread.

## When not to

- The task is small and its full output is needed in the main context anyway.
- Each step depends on the last. That is sequential reasoning the parent should
  hold itself.
- You need one quick fact. A direct read is cheaper than a whole agent.

## How to brief a subagent

- Give it one clear job and only the artifacts it needs (the draft, `eval.md`).
  Context it doesn't need defeats the purpose.
- State the output shape you want back: a pass/fail table, a short summary, a
  ranked list, search results. You keep only what it returns.
- For grading, never reuse an agent. Each fix gets a brand new grader so the
  verdict stays clean.

## The grading loop (the most common use)

1. Editor produces a draft.
2. Fresh subagent grades the draft against `eval.md`, returns pass/fail per check.
3. Editor fixes every fail.
4. A new fresh subagent re-grades.
5. Repeat until all checks pass. Editor and grader never share a context window.

## In SKILL.md

Name the subagent triggers explicitly so the skill knows when to fan out:
"Grade in a fresh subagent," or "for repos over 50 files, search in a subagent."
A trigger the skill can't see is a trigger it won't use.
