# WORKFLOW.md — How Work Happens Here

This repository runs on a single loop. The engineer describes intent; Claude
turns it into a plan, builds it, validates it, and keeps the tracking documents
current.

```
        ┌──────────────────────────────────────────────────────────┐
        │                                                          │
   ①  PRD.md  ──▶  ②  PROGRESS.md  ──▶  ③  .agent/plans/  ──▶  ④  build  ──▶  ⑤  test
   master plan      milestone tracker      task-level plan       implement      validate
        ▲                   ▲                                                     │
        │                   └──────────── update after every task ────────────────┘
        └──────────── amend when scope changes ───────────────────────────────────┘
```

## The five artifacts

| Artifact | Owner | Purpose |
|----------|-------|---------|
| `PRD.md` | Engineer, drafted by Claude | The master plan. What is being built, for whom, with what constraints, split into milestones. |
| `PROGRESS.md` | Claude | Live status of every milestone and phase. The single source of truth for "where are we". |
| `.agent/plans/{N}.{name}.md` | Claude | One executable plan per task, detailed enough to build without further questions. |
| `.agent/builds/{N}.{name}-build.md` | Claude | What was actually built, and any deviations. |
| `.agent/builds/{N}.{name}-test.md` | Claude | What was validated, what failed, and why. |

---

## ① Fill in the PRD

`PRD.md` ships empty. It is the master plan — nothing else gets built until it
exists.

Command: **`/prd`**

The engineer describes the product in plain language. Claude then:

1. Asks the questions needed to fill every section (problem, users, scope,
   stack, constraints, success criteria). It asks in small batches, not
   fifty questions at once.
2. Proposes a milestone breakdown — each milestone independently shippable and
   demoable.
3. Writes the completed `PRD.md`.
4. Immediately generates `PROGRESS.md` from the milestones.

**Trigger it automatically:** if `PRD.md` is still the empty template and the
engineer starts describing what they want to build, run this flow instead of
jumping into code.

## ② Generate the progress tracker

Command: **`/progress`**

`PROGRESS.md` is derived from `PRD.md` — never hand-maintained in parallel.
Regenerate or amend it when the PRD's milestones change.

Status convention:

- `[ ]` not started
- `[-]` in progress
- `[x]` complete

## ③ Plan the next task

Command: **`/plan [optional topic]`**

Claude picks the next unstarted item from `PROGRESS.md` (or the topic given),
then writes `.agent/plans/{N}.{kebab-name}.md` with:

- A complexity indicator — `✅ Simple` / `⚠️ Medium` / `🔴 Complex`
- **Goal** — what this delivers and why
- **Files to create / modify** — a table of file → change
- **Phases** — ordered steps, each with at least one concrete validation test
- **Definition of Done** — observable outcomes

`🔴 Complex` means the plan is too big for one pass: split it into sub-plans
before building.

The sequence number `{N}` is the highest existing prefix in `.agent/plans/`
plus one. Claude appends the matching section to `PROGRESS.md` as part of this
step.

## ④ Build

Command: **`/build .agent/plans/{N}.{name}.md`**

Claude reads the whole plan, implements phases in order, runs the plan's
validations, fixes what it breaks, then writes
`.agent/builds/{N}.{name}-build.md` and ticks the boxes in `PROGRESS.md`.

Code is not "built" until it has been run. Compiling is not evidence.

## ⑤ Test

Command: **`/test .agent/plans/{N}.{name}.md`**

Claude runs the plan's validations, the project test suite, and lint/type
checks; writes `.agent/builds/{N}.{name}-test.md` with a `PASS` / `FAIL`
verdict. On failure it writes a fix plan
(`.agent/plans/{N+1}.fix-{name}.md`) — and changes no code. Fixes go through
`/build` like anything else.

---

## What Claude does without being asked

These are standing rules, not suggestions:

1. **Read `PROGRESS.md` and `PRD.md` at the start of a session** before
   answering questions about what to do next.
2. **Refuse to build without a plan.** If asked to implement something
   non-trivial and no plan covers it, write the plan first and get a yes.
3. **Update `PROGRESS.md` after every completed phase** — same turn, not later.
4. **Amend `PRD.md` when scope changes.** If the engineer asks for something
   outside the PRD, say so, and offer to add it as a new milestone rather than
   silently widening scope.
5. **Write the build/test report** at the end of every `/build` and `/test`.
6. **Flag drift.** If `PROGRESS.md` claims something is complete and the code
   says otherwise, report the discrepancy instead of trusting the document.

## Session start

Command: **`/onboard`** — Claude scans the repo, reads the docs, checks git
state, and reports what the project is and where it stands. Run it on a fresh
clone or after a long gap.
