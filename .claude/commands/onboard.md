---
description: Onboard Claude Code into the codebase
---

# Onboard

Build enough context to work effectively in this repository, without
over-reading.

## Process

1. **Scan structure**
   - `git ls-files` (or list the tree if this is not a git repo yet)

2. **Read the governing documents, in this order**
   - `WORKFLOW.md` — how work happens here (mandatory)
   - `CLAUDE.md` and the relevant `docs/standards/` files
   - `PRD.md` — the master plan
   - `PROGRESS.md` — where the project stands
   - `README.md`

3. **Read the code that explains the shape**
   - Entry points and config
   - Core models / schemas
   - Do not attempt to read the whole codebase.

4. **Check state**
   - `git status` and `git log -10 --oneline`
   - The most recent files in `.agent/plans/` and `.agent/builds/`

## Output

A brief summary:

- What this project does
- Tech stack
- How the codebase is organised
- Current milestone and what is next per `PROGRESS.md`
- Current branch, working tree state, recent activity
- Any drift you noticed between the docs and the code

## If this is a fresh template

If `PRD.md` is still the empty template, say so and tell the engineer the first
step is `/prd` — describe what you want to build, and the PRD and progress
tracker get written from that.

## Guardrails

- Prefer breadth over deep implementation detail.
- Treat repo instructions and project docs as higher priority than architecture
  you infer from the code.
- Call out uncertainty where key files are missing or contradictory.
