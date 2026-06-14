# Auditing Skills

The final pass before shipping. Goal: same meaning, fewer words, no AI tics, no
structural gaps. Work in three phases, and don't jump to wording before the
structure is sound.

## Phase 1: Structural health (matters most)

Answer these about the skill. If any answer is no, fix the structure before
touching wording.

1. Can you state the skill's job in one sentence? If not, it lacks clarity.
2. Does the description name *when* to trigger (a moment), not just what it does?
3. Does the skill say what context or input it needs before it can work?
4. Does it explain the *why* for non-obvious rules? ALL-CAPS and rigid MUSTs
   usually signal a missing reason; "do X because Y" works better.
5. Would a smart model follow this and produce good output without asking
   mid-task? Obvious gaps won't be fixed by better wording.

## Phase 2: Progressive disclosure

Skills load in layers: name and description (always in context), SKILL.md body
(on trigger), bundled files (on demand). Check the layers are used well.

- Keep SKILL.md tight. About one page, roughly 150 lines of prose, is a good
  target. Templates and examples don't count against that the same way.
- Move long reference material (style guides, schemas, complex tool usage) into
  `references/` and point to it with one line.
- Only add a tool when the skill needs a capability that can't be written as
  simple instructions or is deterministic. Keep it inline in SKILL.md unless 
  it's used only in a niche context or its instructions are too complex to keep 
  inline.
- The goal is loading less context when it isn't needed, not shorter for its own
  sake.

## Phase 3: Wording and AI-slop

- Cut em-dashes, "X, not Y" constructions, and filler ("genuinely," "simply,"
  "in order to," "it's important to note").
- Cut duplicate rules. Say each thing once, in the best place.
- Make every instruction scannable. A reader should grasp SKILL.md in a minute.
- Confirm the description still triggers on a real moment and names the tools,
  skills, and subagent triggers the skill uses.

## Final check

Re-read SKILL.md cold. If it reads like a person wrote it for someone who needs
to run it without understanding any context outside of the skill, ship it.
