---
name: progress
description: Generate or reconcile PROGRESS.md from PRD.md and the actual repository state. Use after the PRD is written or amended, when milestones change, when the engineer asks where the project stands, or when the tracker may have drifted from what is really implemented. Preserves completed work, links plans and build reports, and reports any discrepancy between the tracker and the code.
---

# Progress

`PROGRESS.md` is derived from `PRD.md`, never maintained independently.

## Workflow

1. Read `PRD.md`, the current `PROGRESS.md`, `.agent/plans/` and
   `.agent/builds/`.

2. If `PRD.md` is still the empty template, stop and say the `prd` skill must
   run first. Do not invent milestones.

3. Sync milestones.
   Every PRD milestone gets a section, in PRD order, with checkbox phases, the
   plan path and a status line. Preserve existing checkbox states and status
   notes — never reset completed work. Add new milestones; mark removed ones
   `Dropped` with a reason rather than deleting the history.

4. Reconcile against reality.
   For each milestone claimed complete, spot-check that the files named in its
   plan and build report exist and contain what was described. Report any
   discrepancy explicitly — a tracker that lies is worse than no tracker.

5. Link artifacts.
   Attach matching `.agent/plans/` and `.agent/builds/` paths to each milestone.

6. Update the header — current milestone and today's date.

7. Carry forward blockers and decision-log entries, adding anything discovered
   while reconciling.

8. Report what changed, what is next, and any drift found.

## Guardrails

- Do not change code.
- Do not mark anything complete on the strength of the document alone.
