---
name: test
description: Validate work that was implemented from a repository plan and create follow-up fix plans when needed. Use when given a plan file, usually from `.agent/plans/`, to read that plan plus any matching build report, run the plan's validations and the project's tests and checks, analyze failures, update PROGRESS.md, save a `-test.md` report in `.agent/builds/`, and create the next `fix-...` plan if anything fails. Do not use this skill to change code.
---

# Test

Validate implementation against the provided plan and leave the code untouched.

## Workflow

1. Read the plan file fully.
   Extract the success criteria, validation commands, expected artifacts, and
   naming context for related reports.

2. Read the matching build report when present.
   Look in `.agent/builds/` for the same sequence and base name with the
   `-build.md` suffix. Use it to understand what was actually implemented and
   any deviations.

3. Run checks in this order.
   Validation steps specified in the plan; then the project test suite; then
   linting and type-checking. Where the change is user-facing, exercise it in a
   browser and confirm the rendered result.

4. Evaluate failures precisely.
   For each failing check, identify what failed, the root cause, and whether the
   issue is in the implementation or in the test.

5. Update `PROGRESS.md`.
   Mark the milestone complete only on `PASS`. On `FAIL`, set the status to what
   is actually true and record the blocker.

6. Save the test report.
   Write to `.agent/builds/` using the plan's sequence and base name plus
   `-test.md`.

7. Create a fix plan when needed.
   If any relevant check fails, create the next plan in `.agent/plans/` using
   the naming pattern `{next-sequence}.fix-{plan-name}.md`.

## Test Report

Include:

- Checks and validations run
- Pass and fail counts when available
- Failure details with file or function context and root cause
- Blockers: missing credentials, unavailable services, sandbox restrictions
- Overall verdict: `PASS` or `FAIL`

Example:

- Plan: `.agent/plans/4.user-auth.md`
- Test report: `.agent/builds/4.user-auth-test.md`

## Guardrails

- Do not make code changes. Fixes go through the `build` skill.
- Do not skip the build report lookup when it exists.
- Do not stop at raw command output; interpret failures into actionable root
  causes.
- Do not mark anything as passing that was not actually run.
