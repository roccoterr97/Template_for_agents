---
description: Plan the next task and save it to .agent/plans/
argument-hint: [optional: task description or topic]
---

# Plan

## Context

Use `$ARGUMENTS` as the task if provided. Otherwise infer it from the
conversation, or take the next unstarted item from `PROGRESS.md`.

If `PRD.md` is still the empty template, stop and run the `/prd` flow instead —
there is nothing to plan against yet.

## Process

1. **Read context** — `PROGRESS.md`, `PRD.md`, `CLAUDE.md`, and the standards
   file in `docs/standards/` for the stack you are about to touch. Check
   `.agent/plans/` only for background on related work.

2. **Inspect the code** before planning against it. The plan must name real
   files and real functions, not assumed ones.

3. **Sequence number** — list `.agent/plans/`, find the highest numeric prefix,
   add 1.

4. **Write the plan** — save to `.agent/plans/{N}.{kebab-name}.md`:

   - **Complexity** — `✅ Simple` / `⚠️ Medium` / `🔴 Complex`
   - **Goal** — what this delivers and why, tied to a PRD milestone
   - **Context** — what already exists that this builds on
   - **Files to create / modify** — table of file → change
   - **Phases** — ordered, each with concrete Steps and at least one
     **Validation** test that can actually be run (a command, a request, a UI
     check) with its expected result
   - **Definition of Done** — observable outcomes
   - **Risks / open questions** — anything that could force a deviation

   Detailed enough to execute without further questions. If it is
   `🔴 Complex`, split it into numbered sub-plans instead of writing one
   oversized file.

5. **Update PROGRESS.md** — append or expand the milestone section:

   ```
   ### Milestone {N}: {Title}
   - [ ] Phase 1: ...
   - [ ] Phase N: ...
   **Plan:** `.agent/plans/{N}.{name}.md`
   **Status:** Not started.
   ```

6. **Confirm** — report the file path, complexity, and a one-paragraph summary.
   Suggest `/build .agent/plans/{N}.{name}.md` as the next step.

## Guardrails

- Do not write implementation code in this command.
- Do not plan work that is outside the PRD without saying so — offer to add it
  to the PRD as a new milestone first.
- Every phase needs a validation step. A phase you cannot verify is not planned.
