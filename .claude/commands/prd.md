---
description: Interview the engineer and write the PRD (the master plan)
argument-hint: [optional: one-line description of what you want to build]
---

# PRD

Turn the engineer's intent into a complete `PRD.md`. This is the master plan —
every plan, build and progress entry downstream derives from it.

## Context

Use `$ARGUMENTS` as the starting description if provided. Otherwise ask what
they want to build before doing anything else.

Read `PRD.md` first. If it already has real content, do **not** overwrite it —
report what is already there and ask whether to amend a section, add a
milestone, or start over.

## Process

1. **Understand the idea.** Read what the engineer gave you. Restate it in two
   sentences and confirm you have it right.

2. **Interview.** Ask only what you cannot reasonably infer, in batches of 3–5
   questions, easiest first. Cover:
   - Problem, and who has it
   - Target users, and how technical they are
   - The two or three things the product must do well
   - Explicit out-of-scope items
   - Stack preferences and anything already decided
   - Hard constraints: budget, latency, compliance, existing systems
   - What "done and successful" looks like

   Propose a sensible default with every question so the engineer can answer
   "yes" rather than write an essay. Stop asking once you can fill every
   section; do not interrogate.

3. **Propose milestones.** Present a 4–8 milestone breakdown for approval before
   writing the file. Each milestone must be independently shippable and
   demoable, and ordered so that each one de-risks the next. Milestone 1 should
   produce something runnable end-to-end, however thin.

4. **Write `PRD.md`.** Fill every section of the template. Remove the
   instruction block at the top. Keep it concrete — no filler, no restating the
   question as an answer. Anything genuinely undecided goes under **Open
   Questions**, not into a vague sentence.

5. **Generate `PROGRESS.md`** from the Milestones section — same as the
   `/progress` command. Every milestone gets a section with `[ ]` status and no
   phases yet (phases are added by `/plan`).

6. **Report.** Summarise the PRD in one paragraph, list the milestones, and name
   the first thing to plan. Suggest `/plan` as the next step.

## Guardrails

- Do not write code in this command.
- Do not invent requirements the engineer never mentioned — ask, or list it as
  an open question.
- Do not pad the document. A short, precise PRD beats a long, hedged one.
- If the engineer's idea is too large to build sensibly, say so, and propose the
  smallest version that is still useful as Milestone 1.
