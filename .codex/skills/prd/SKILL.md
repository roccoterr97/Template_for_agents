---
name: prd
description: Interview the engineer and write the project's master plan into PRD.md. Use when PRD.md is still the empty template and the engineer starts describing what they want to build, when they ask to define or scope a new product, or when an existing PRD needs a section amended or a milestone added. Produces a complete PRD plus a generated PROGRESS.md, and writes no code.
---

# PRD

Turn the engineer's intent into a complete `PRD.md`. This is the master plan —
every plan, build and progress entry downstream derives from it.

Read `PRD.md` first. If it already has real content, do not overwrite it. Report
what is there and ask whether to amend a section, add a milestone, or restart.

## Workflow

1. Understand the idea.
   Restate it in two sentences and confirm before going further.

2. Interview.
   Ask only what cannot reasonably be inferred, in batches of 3–5 questions,
   easiest first. Cover: the problem and who has it; target users; the two or
   three things the product must do well; explicit out-of-scope items; stack
   preferences and decisions already made; hard constraints (budget, latency,
   compliance, existing systems); what "done and successful" looks like.

   Propose a sensible default with every question so the engineer can answer
   "yes" rather than write an essay. Stop once every section can be filled.

3. Propose milestones.
   Present a 4–8 milestone breakdown for approval before writing the file. Each
   milestone independently shippable and demoable, ordered so each de-risks the
   next. Milestone 1 produces something runnable end-to-end, however thin.

4. Write `PRD.md`.
   Fill every section of the template and remove the instruction block at the
   top. Keep it concrete. Genuinely undecided items go under Open Questions.

5. Generate `PROGRESS.md` from the Milestones section — one section per
   milestone, `[ ]` status, no phases yet (phases come from the planning skill).

6. Report.
   One-paragraph summary, the milestone list, and the first thing to plan.

## Guardrails

- Do not write code.
- Do not invent requirements that were never mentioned — ask, or record them as
  open questions.
- Do not pad. A short precise PRD beats a long hedged one.
- If the idea is too large to build sensibly, say so and propose the smallest
  useful version as Milestone 1.
