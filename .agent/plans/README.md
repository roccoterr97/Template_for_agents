# Plans

One file per task, written by `/plan`. Never edited by hand mid-build — if the
plan turns out to be wrong, the deviation is recorded in the build report.

**Naming:** `{sequence}.{kebab-name}.md` — `1.project-scaffold.md`,
`2.user-auth.md`, `3.fix-user-auth.md`

The sequence number is the highest existing prefix plus one, and it ties the
plan to its reports in `../builds/`.

**Structure:** complexity indicator, Goal, Context, Files to create/modify,
Phases (each with a runnable Validation), Definition of Done, Risks.

See [WORKFLOW.md](../../WORKFLOW.md).
