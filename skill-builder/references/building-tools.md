# Building Tools

A tool is a file in `tools/` the skill runs to do something its instructions
alone can't. Most skills never need one. Reach for a tool only after the tool
test in SKILL.md shows inline instructions won't do the job.

## When a skill needs a separate tool

- The capability has to execute, not be described: parse a CSV, call an API,
  render a chart, transform a file, run a calculation.
- It must run the same way every time. Prose drifts between runs; a script is
  deterministic.
- The model would otherwise rewrite the same helper on every run. Write it once,
  ship it in `tools/`.

## When to keep it inline instead

- The instructions are short and the model can just follow them.
- It runs on every single use and is simple. Inline is faster to load and easier
  to maintain.

## What goes in tools/

- One file per tool, named for what it does (`extract_tables.py`, not `util.py`).
- A short header comment: what it does, its inputs, its outputs, how to run it.
- Clean failure: exit non-zero with a readable message so the skill can react
  instead of guessing.
- No hidden state. Same input, same output.

## How SKILL.md should reference a tool

Name the tool, say when to run it, and give the exact command. Example:

> To extract tables, run `python tools/extract_tables.py <pdf>`. It writes
> `tables.csv`. Only needed when the source is a PDF.

A tool nobody knows when to run is dead weight. The trigger lives in SKILL.md.

## Keep tools honest

- Don't add a tool to look sophisticated. Each one is load cost and maintenance
  cost.
- Prefer the platform's built-in tools and existing skills before writing your
  own.
