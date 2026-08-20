# Build and test reports

The record of what was actually built and what was actually verified — as
opposed to what was planned. Written by `/build` and `/test`.

**Naming** mirrors the plan's sequence and base name:

| Plan | Build report | Test report |
|------|--------------|-------------|
| `../plans/2.user-auth.md` | `2.user-auth-build.md` | `2.user-auth-test.md` |

A build report lists phases completed, files changed, validation commands and
their real outcomes, deviations from the plan, and anything left blocked.

A test report lists the checks run, failures with root causes, blockers, and a
`PASS` / `FAIL` verdict.

See [WORKFLOW.md](../../WORKFLOW.md).
