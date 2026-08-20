---
name: onboard
description: Inspect this repository and produce a concise onboarding summary for a new session. Use when getting oriented in the codebase, especially at the start of work, by scanning tracked files, reading the governing documents (WORKFLOW.md, CLAUDE.md, PRD.md, PROGRESS.md), checking entry points and core schemas, reviewing git state, and summarizing what the project does, its stack, structure, current milestone, and recent activity.
---

# Onboard

Build enough context to work effectively in the current repository without
over-reading.

## Workflow

1. Scan the repo structure.
   Prefer `git ls-files` or an equivalent file inventory so the summary reflects
   the actual project surface area.

2. Read the governing documents, in this order.
   `WORKFLOW.md` (how work happens here — mandatory), `CLAUDE.md` and the
   relevant `docs/standards/` files, `PRD.md` (the master plan), `PROGRESS.md`
   (where the project stands), `README.md`, `AGENTS.md` if present.

3. Inspect entry points and core shapes.
   Main entry points, config files, core models or schemas. Do not read the
   whole codebase — focus on how the app starts, how data flows, and where the
   important modules live.

4. Check current state.
   `git status`, recent commits, and the most recent files in `.agent/plans/`
   and `.agent/builds/`.

5. Return a concise onboarding summary. Keep it brief and decision-useful.

## Output

Include:

- What the project does
- Main tech stack
- How the codebase is organized
- Current milestone and next step per `PROGRESS.md`
- Current branch, working tree state, recent activity
- Any drift noticed between the documents and the code

If `PRD.md` is still the empty template, say so: this is a fresh template, and
the first step is the `prd` skill — describe what you want to build, and the PRD
and progress tracker get written from that.

## Guardrails

- Prefer breadth over deep implementation detail.
- Read enough to orient future work, not enough to exhaust the context window.
- Treat repo instructions and project docs as higher priority than inferred
  architecture.
- Call out uncertainty when key files are missing or contradictory.
