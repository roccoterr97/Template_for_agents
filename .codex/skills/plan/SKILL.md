---
name: plan
description: Write an executable implementation plan for the next task and save it to `.agent/plans/`. Use when the engineer asks what to build next, asks for a plan or approach for a feature, or requests non-trivial implementation work that no existing plan covers. Reads PRD.md and PROGRESS.md, inspects the real code, writes a numbered plan with per-phase validation, and updates PROGRESS.md. Writes no implementation code.
---

# Plan

Produce one executable plan for one task, detailed enough to build from without
further questions.

If `PRD.md` is still the empty template, stop and run the `prd` skill instead —
there is nothing to plan against yet.

## Workflow

1. Read context.
   `PROGRESS.md`, `PRD.md`, `CLAUDE.md`, and the `docs/standards/` file for the
   stack about to be touched. Take the task from the user's request, or the next
   unstarted item in `PROGRESS.md`.

2. Inspect the code before planning against it.
   The plan must name real files and real functions, not assumed ones.

3. Determine the sequence number.
   Highest numeric prefix in `.agent/plans/`, plus one.

4. Write `.agent/plans/{N}.{kebab-name}.md` containing:

   - Complexity indicator: `✅ Simple` / `⚠️ Medium` / `🔴 Complex`
   - Goal — what this delivers and why, tied to a PRD milestone
   - Context — what already exists that this builds on
   - Files to create / modify — a table of file → change
   - Phases — ordered Steps, each phase with at least one runnable Validation
     and its expected result
   - Definition of Done — observable outcomes
   - Risks and open questions

   `🔴 Complex` means split into numbered sub-plans rather than writing one
   oversized file.

5. Update `PROGRESS.md` — append or expand the milestone section with unchecked
   phases, the plan path, and `Status: Not started.`

6. Report the file path, complexity, and a one-paragraph summary.

## Guardrails

- Do not write implementation code.
- Do not plan work outside the PRD without saying so — offer to add it to the
  PRD as a new milestone first.
- Every phase needs a validation step. A phase that cannot be verified is not
  planned.
