---
name: build
description: Execute an approved implementation plan for this repository. Use when given a plan file, usually from `.agent/plans/`, and it should be read fully, implemented in order, validated with the plan's own checks, reflected in PROGRESS.md, and written up as a matching build report in `.agent/builds/` with a `-build.md` suffix.
---

# Build

Implement work from the provided plan file. Treat the plan as the execution
contract unless the user gives newer explicit instructions. If no plan exists
for the work being asked for, run the `plan` skill first.

## Workflow

1. Read the entire plan before changing anything.
   Extract the goal, ordered phases, required validations, expected artifacts,
   and any constraints or assumptions.

2. Read the standards.
   `CLAUDE.md` plus the `docs/standards/` file for the stack being touched.

3. Execute the plan in order.
   Make the smallest defensible set of changes that satisfies each phase. Follow
   project conventions and preserve unrelated user changes.

4. Run the plan's validation steps.
   Execute the checks named in the plan. If a validation fails because of your
   implementation and the fix is local and clear, fix it and rerun. If
   validation is blocked by missing credentials, unavailable services, or
   sandbox limits, record the exact blocker and continue with what is unblocked.

5. Clean up before reporting.
   Lint and type-check every file touched; remove unused imports, variables and
   parameters, scaffolding, and debug output.

6. Update `PROGRESS.md`.
   Tick completed phases, set the milestone status, update the header date, and
   record any new blocker.

7. Save a build report.
   Write to `.agent/builds/` using the plan's sequence and base name plus
   `-build.md`.

## Build Report

Include:

- Phases completed
- Files created or modified
- Validation commands run and their actual outcomes
- Any deviations from plan and why
- Anything left blocked

Example:

- Plan: `.agent/plans/4.user-auth.md`
- Report: `.agent/builds/4.user-auth-build.md`

## Guardrails

- Do not skip reading the full plan.
- Do not stop at code changes when the plan requires validation. Code that has
  not been run is not built.
- Do not invent extra scope unless validation forces a necessary fix — and say
  so in the report.
- Report failures honestly, with the actual output. Never describe something as
  working that was not run.
- Keep the report factual and specific enough for a later testing pass to use as
  context.
