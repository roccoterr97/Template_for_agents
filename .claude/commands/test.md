---
description: Test what has been built and plan fixes for anything broken
argument-hint: [path to plan file]
---

# Test and plan

Read context: `$ARGUMENTS`

If no plan is given, use the plan for the most recently built milestone in
`PROGRESS.md`.

## Process

1. **Understand what was built** — read the plan. If a matching build report
   exists in `.agent/builds/` (same sequence and name, `-build.md` suffix), read
   it too for what was actually implemented and any deviations.

2. **Run every available check**, in this order:
   - The validation steps named in the plan
   - The project test suite (`pytest`, `npm test`, …)
   - Lint and type checks
   - Where the change is user-facing, exercise it in a browser via an
     appropriate MCP and confirm the actual rendered result

3. **Evaluate each failure** — what broke (file, function, assertion), why
   (root cause, not the error string), and whether it is a test problem or an
   implementation problem.

4. **Save a test report** to `.agent/builds/` using the plan's sequence and base
   name plus `-test.md` (plan `4.user-auth.md` →
   `.agent/builds/4.user-auth-test.md`). Include:
   - Checks run, with pass/fail counts
   - Failure details: file, root cause, classification
   - Blockers (missing credentials, unavailable services, sandbox limits)
   - Overall verdict: `PASS` or `FAIL`

5. **Update `PROGRESS.md`** — mark the milestone complete only on `PASS`. On
   `FAIL`, set the status to what is actually true and record the blocker.

6. **If everything passes** — say so, confirm the plan's Definition of Done is
   met, and name the next milestone to plan.

7. **If anything fails** — write a fix plan at
   `.agent/plans/{next-sequence}.fix-{plan-name}.md` following the standard plan
   structure (complexity indicator, phases, validation per phase).

## Guardrails

- **Do not change code in this command.** It produces reports and a plan only —
  fixes go through `/build`.
- Do not stop at raw command output; interpret failures into actionable root
  causes.
- Do not mark anything as passing that you did not actually run.
