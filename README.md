# Project Template

A starting point for building software with an AI coding agent. It ships with no
product in it — just the workflow, the engineering standards, and the commands
that hold them together.

## What's in the box

| File | What it is |
|------|------------|
| [`PRD.md`](./PRD.md) | **Empty.** The master plan — fill this in first. |
| [`PROGRESS.md`](./PROGRESS.md) | **Empty.** Live status, generated from the PRD. |
| [`WORKFLOW.md`](./WORKFLOW.md) | How work happens here: plan → build → test → track. |
| [`CLAUDE.md`](./CLAUDE.md) | Coding standards that apply to every change. |
| [`docs/standards/`](./docs/standards/) | Stack-specific standards (Python, TypeScript, database). |
| `.agent/plans/` | One plan file per task. |
| `.agent/builds/` | Build and test reports for each plan. |
| `.claude/commands/` | Slash commands for Claude Code. |
| `.codex/skills/` | The same workflow as Codex skills. |

## Getting started

1. Download or clone this folder and rename it to your project.
2. Install [Claude Code](https://docs.claude.com/en/docs/claude-code) (or Codex).
3. Copy the env template:

```bash
cp .env.example .env
```

4. Open the folder in your editor and start the agent:

```bash
claude
```

5. Run `/onboard` so the agent reads the repo, then **describe what you want to
   build**. That is the only input needed to start.

## The flow

```
/prd  ──▶  /progress  ──▶  /plan  ──▶  /build  ──▶  /test  ──▶  back to /plan
```

| Step | Command | What happens |
|------|---------|--------------|
| 1. Define | `/prd` | You describe the product in plain language. The agent interviews you, writes `PRD.md`, and breaks it into milestones. |
| 2. Track | `/progress` | `PROGRESS.md` is generated from those milestones. Runs automatically at the end of `/prd`. |
| 3. Plan | `/plan` | The agent takes the next unstarted milestone and writes a detailed, validated plan into `.agent/plans/`. |
| 4. Build | `/build <plan>` | The plan is implemented, validated, and written up as a build report. `PROGRESS.md` is updated. |
| 5. Test | `/test <plan>` | Everything is re-run and verified. On failure, a fix plan is written — no code is touched. |

Then loop back to step 3 for the next milestone. `PROGRESS.md` always answers
"where are we"; `.agent/` always answers "how did we get here".

You do not have to remember the commands. Describe what you want and the agent
follows the same flow — see "What Claude does without being asked" in
[WORKFLOW.md](./WORKFLOW.md).

## Standards

[`CLAUDE.md`](./CLAUDE.md) is loaded automatically and applies to every change.
The files in `docs/standards/` are **not** auto-loaded — the agent reads the one
matching the stack it is about to touch.

Adapt them. They are opinionated defaults, not scripture; if your project does
things differently, edit the standard rather than letting the code and the
document disagree.

## Before you build

Delete or replace, as they apply to your project:

- The instruction blocks at the top of `PRD.md` and `PROGRESS.md`
- Any `docs/standards/` file for a stack you are not using
- This README — describe your actual project instead
