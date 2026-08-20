# AGENTS.md

Instructions for any coding agent working in this repository.

## Read first

1. [`WORKFLOW.md`](./WORKFLOW.md) — how work is planned, built, validated and
   tracked here. Mandatory, every session.
2. [`CLAUDE.md`](./CLAUDE.md) — engineering standards. They apply to every
   change regardless of which agent makes it.
3. `docs/standards/` — stack-specific rules. Not auto-loaded; read the file for
   the stack you are about to touch.
4. [`PRD.md`](./PRD.md) — the master plan.
5. [`PROGRESS.md`](./PROGRESS.md) — where the project currently stands.

## The loop

```
PRD.md  ──▶  PROGRESS.md  ──▶  .agent/plans/  ──▶  build  ──▶  test
```

Claude Code exposes these as `/prd`, `/progress`, `/plan`, `/build`, `/test`
(`.claude/commands/`). Codex exposes the same workflow as skills
(`.codex/skills/`). Other agents should follow `WORKFLOW.md` directly.

## Standing rules

- If `PRD.md` is still the empty template, the first job is to fill it in — not
  to write code.
- Do not implement anything non-trivial without a plan in `.agent/plans/`.
- Update `PROGRESS.md` in the same turn as the work it describes.
- Write a build report after building and a test report after testing, both in
  `.agent/builds/`.
- Report failures and blockers honestly. Never mark something complete that was
  not actually run.
- Say so when a request falls outside the PRD, and offer to add it as a
  milestone rather than silently widening scope.
