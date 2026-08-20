---
description: Generate or reconcile PROGRESS.md from the PRD and the actual repo state
---

# Progress

`PROGRESS.md` is derived from `PRD.md`, never maintained independently. This
command regenerates it and reconciles it against what is really in the repo.

## Process

1. **Read** `PRD.md`, the current `PROGRESS.md`, `.agent/plans/` and
   `.agent/builds/`.

2. **If `PRD.md` is still the empty template** — stop. Tell the engineer to run
   `/prd` first. Do not invent milestones.

3. **Sync milestones.** Every milestone in the PRD gets a section in
   `PROGRESS.md`, in PRD order:

   ```
   ### Milestone {N}: {Name}

   - [ ] Phase 1: ...

   **Plan:** `.agent/plans/{N}.{name}.md`
   **Status:** Not started.
   ```

   Preserve existing checkbox states and status notes — never reset completed
   work. Add new milestones, mark removed ones as `Dropped` with a reason rather
   than deleting the history.

4. **Reconcile against reality.** For each milestone claimed complete, spot-check
   that the files its plan and build report name actually exist and contain what
   was described. Report any discrepancy explicitly rather than trusting the
   document — a tracker that lies is worse than no tracker.

5. **Link artifacts.** Attach the matching `.agent/plans/` and `.agent/builds/`
   paths to each milestone.

6. **Update the header** — current milestone and today's date.

7. **Carry forward** blockers and decision-log entries. Add any blocker you
   discovered while reconciling.

8. **Report** — what changed, what is next, and any drift you found between the
   tracker and the code.
