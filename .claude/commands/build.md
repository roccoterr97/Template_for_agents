---
description: Build from the plan
argument-hint: [path to plan file]
---

# Build

Read and execute: `$ARGUMENTS`

If no plan is given, take the plan for the current in-progress milestone from
`PROGRESS.md`. If no plan exists for the work being asked for, stop and run
`/plan` first.

## Process

1. **Read the entire plan** before changing anything — goal, ordered phases,
   validations, definition of done, constraints.

2. **Read the standards** — `CLAUDE.md` plus the `docs/standards/` file for the
   stack you are touching.

3. **Execute phases in order.** Make the smallest defensible set of changes that
   satisfies each phase. Follow existing project conventions and preserve
   unrelated changes in the working tree.

4. **Validate as you go.** Run each phase's validation before moving on. If a
   validation fails because of your implementation and the fix is local and
   clear, fix it and re-run. If it is blocked by missing credentials, an
   unavailable service, or a sandbox limit, record the exact blocker and
   continue with what is unblocked.

5. **Clean up before reporting** — lint and type-check every file you touched,
   remove unused imports/variables/parameters, delete scaffolding and debug
   output. See CLAUDE.md §13 Definition of done.

6. **Update `PROGRESS.md`** — tick completed phases, set the milestone status,
   update the header date, and add any new blocker you hit.

7. **Save a build report** to `.agent/builds/` using the plan's sequence and
   base name plus `-build.md` (plan `4.user-auth.md` →
   `.agent/builds/4.user-auth-build.md`). Include:
   - Phases completed
   - Files created / modified
   - Validation commands run and their actual outcomes
   - Deviations from the plan, and why
   - Anything left blocked

8. **Report** — what was built, what was verified, what is left. Suggest
   `/test` as the next step.

## Guardrails

- Do not skip reading the full plan.
- Do not stop at code changes when the plan requires validation. Code that has
  not been run is not built.
- Do not invent scope beyond the plan unless a validation failure forces a
  necessary fix — and then say so in the report.
- Report failures honestly, with the actual output. Never describe something as
  working that you did not run.
