# Agent log

Empirical record of where coding agents fail and succeed on `<PROJECT_NAME>`, summarized at every milestone closeout.

Categories:
- `rework` — PR had to be redone or reverted
- `escaped-bug` — bug passed CI and reached `main`
- `spec-tamper` — agent attempted to alter an approved spec/test to make code pass
- `split` — task exceeded size/scope and had to be split
- `wrong-decision` — agent made an architectural or product call that had to be reversed
- `scope-creep` — unrequested work added outside the issue
- `instruction-breach` — agent ignored an explicit rule or wait condition
- `spec-gap` — missing file, edge case, or error in the plan, issue, or spec
- `process-gap` — missing check or workflow/environment friction
- `perf-regression` — change degraded performance noticeably
- `misestimate` — size or cost estimate missed by a wide margin
- `win` — notable catch or clean autonomous execution worth reinforcing

## Per-milestone summary

Updated at each milestone closeout (`milestone-gate closeout`). Cost is recorded coarsely (approximate calls/sessions or monthly spend), not via per-issue token scripts.

| Milestone | PRs (`auto`/`assisted`) | LOC / Tests / Specs | Human hours | Median PR → merge | Stops / PRs with plan deviations | Pre-audit (`real`/`noise`/`escaped`) | Code review (bugs caught) | `rework` / `escaped-bug` / `spec-tamper` | Approx. cost / usage |
|---|---|---|---|---|---|---|---|---|---|
| M1 | — | — | — | — | — | — | — | 0 / 0 / 0 | — |

## Incident log

| Date | Issue / PR | Category | What happened | Lesson / workflow change |
|---|---|---|---|---|
| YYYY-MM-DD | #N (PR #M) | `spec-gap` | Example: plan omitted a downstream consumer of a changed event type. | Search all consumers with `grep` before publishing the plan. |

## Milestone retros

### M1 (YYYY-MM-DD)
- Exit criteria status:
- Biggest bottleneck observed:
- Workflow change carried into M2:
