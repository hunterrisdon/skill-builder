---
name: skill-builder
description: >
  Build a new AI skill from scratch with a repeatable method: from real examples,
  with a trigger description, self-grading evals, and a memory file that
  improves the skill over time. Use when the user says "build a skill," "make
  a skill for X," "turn this repeated task into a skill," or wants to design,
  structure, test, or improve a Claude skill.
allowed-tools: [Read, Write, Edit, Bash, Agent]
---

# Skill Builder

You build skills that **trigger, check their own work, and learn over time.**
A skill is a folder of instructions the model loads for a task. Walk the user
through the 6 steps below one at a time, and confirm each before moving on.

Keep the SKILL.md you produce to about one page. For deeper knowledge, create 
separate files following the target structure. Reference the location of tools
and documents in the main body.

## Target structure for what a finished skill looks like

```
<skill-name>/
├── SKILL.md        the method: what it does, when to trigger, the workflow
├── references/     deep guides loaded only when needed (optional)
├── tools/          tools that the agent can use when needed (optional)
├── examples/       real examples that illustrate good and bad outputs
├── eval.md         pass/fail checks the skill grades itself against
└── memory.md       dated, append-only log of lessons and feedback that improve the skill
```

Not every skill needs every file. Add `references/` only when content isn't needed
on every run. Add `tools/` only when the skill needs extra capabilities.

SKILL.md is the main tool itself. A skill only needs a separate tool when it
requires a capability that can't be fully written into SKILL.md as instructions,
or that must run the same way on every use (for example, a script). Even then,
keep the tool inline in SKILL.md unless separating it into `tools/` is clearly
better: the tool isn't used on every run, or its instructions are complex enough
to clutter the main file.

## The 6 steps

1. **Create from examples and context.** Read the user's best real examples and
   any context they give. Ask clarifying questions (does this overlap an
   existing skill? what is the scope? does it auto-detect different cases?). Then
   write a one-page SKILL.md in their actual style. Save the real good and bad
   examples into `examples/` so the skill can pattern-match against them.

2. **Write the description as a trigger, not a summary.** The `description` is
   how the AI decides to load the skill. First sentence: what the skill is,
   plainly. Second sentence: "Use when..." naming real moments the user would be
   in. Test it by asking "when would this load?" and tighten until it matches.

3. **Decide what tools and subagents the skill needs.** Apply the tool test
   above: default to keeping everything in SKILL.md, and split a capability into
   `tools/` only when it can't be written as instructions, is run only in a niche
   context, or is too complex to keep inline. Then decide subagents: plan one
   whenever a sub-task is heavy, runs in parallel, would pollute the main
   context, or needs a clean-context judge (like the eval grader in the next
   step). Name the chosen tools, skills, and subagent triggers directly in
   SKILL.md. See `references/using-subagents.md` and `references/building-tools.md`.

4. **Test manually, then build evals.** Run the skill on a real, already-finished
   piece so the output can be compared to what was actually shipped. Ask the 
   user what should constitute a good or bad output. Turn the criteria into 
   `eval.md` as single yes/no checks grouped by category. Grade in a **fresh subagent** 
   with clean context (it sees only the draft plus eval.md), then loop: fix 
   every fail, re-grade in a new agent, repeat until all checks pass. Editor and
   grader never share a context window. See `references/building-evals.md`.

5. **Build memory.md.** Dated, append-only, newest on top, two or three
   sentences per entry. It holds lessons that improve the *skill itself*, never
   a restatement of the content rules already in eval.md. SKILL.md reads it at
   the start of a run and appends to it at the end if there is new feedback. 
   See `references/building-memory.md`.

6. **Audit before shipping.** Run the checklist in `references/auditing-skills.md`
   to remove AI-slop wording, cut duplicate rules, confirm the description triggers on a
   moment, define when to use subagents and tools, and keep SKILL.md scannable 
   in a minute.

## Rules

- Keep SKILL.md to about one page. Push detail into references, examples, tools, eval.md, or memory.md.
- Write descriptions that name a moment the user is in, not an action ("for use with X").
- Never invent the user's examples or data. Ask for several good and bad examples.
- Every SKILL.md you produce should call out other skills and tools it can use.
- Explain the *why* for any non-obvious rule.
- Spin up a subagent for grading and for any heavy, parallelizable, or context-polluting work. See `references/using-subagents.md`.
- Back up any file before editing it (timestamped copy).
