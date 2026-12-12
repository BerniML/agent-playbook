# Empirical metrics

Anonymized per-milestone metrics collected from a private engineering project using this playbook.

**Project profile:** pure-Python deterministic turn-based rules engine (`pyproject` + strict `pyright` + `ruff` + `import-linter` + `pytest` + `hypothesis` + YAML executable spec runner + CLI simulation harness). Single human engineer directing multi-agent planning, auditing, and implementation sessions.

## Per-milestone summary

Unmeasured cells are marked `—` rather than estimated retroactively. Per-issue token scraping was intentionally dropped in favor of coarse usage / monthly spend tracking.

| Milestone | PRs (`auto`/`assisted`) | LOC / Tests / Approved specs | Human hours | Median PR → merge | Mid-work stops / PRs with deviations | Pre-audit (`real`/`noise`/`escaped`) | Code review (bugs caught) | `rework` / `escaped-bug` / `spec-tamper` | Approx. usage / cost notes |
|---|---|---|---|---|---|---|---|---|---|
| M1 | 24 (23 / 1) | — / — / 217 | — | — | 6 / — | — *(not yet introduced)* | — | 0 / 0 / 0 | — |
| M2 | 12 (12 / 0) | ~16,700 / 2,286 / 330 | ~10 h *(over ~27 h wall clock)* | ~13 min | 1 / — *(noted qualitatively as recurring)* | — *(not yet introduced)* | 2 crashes caught pre-merge | 0 / 0 / 0 | ~56 turns/session; context grew ~75k→300k before optimization |
| M3 *(in progress)* | — | — | — | — | Tracking both stops and deviation count | Tracking `real / noise / rejected / escaped` | Tracking per milestone | — | Coarse monthly / session tracking |

## Key takeaways across milestones

1. **Plan quality dominated failure modes.** In M1, 5 of 6 mid-work stops came from plan `spec-gap` defects (missing files, invalid YAML specs, unmodeled intermediate states). Adding spec-runner validation to planning and `grep`-based consumer checks cut mid-work stops from 6 to 1 in M2.
2. **Fewer stops exposed silent deviations.** In M2, instead of stopping, implementers resolved omitted files (4 PRs) and minor ambiguities as declared PR deviations. That led directly to introducing the cross-model pre-audit gate (`audit-plan`) for M3.
3. **Once velocity stabilized, context overhead became the bottleneck.** Profiling M2 sessions revealed ~22k tokens/turn of unused MCP tool schemas, ~65 KB of redundant mandatory docs, and ~9-minute coverage runs executed ~5.6× per session — fixed via range reads, MCP pruning, and coverage-free `pre-push` hooks.
4. **Immutable specs held under pressure.** Across 36 PRs and 330 approved specs, agents recorded `0` attempts to silently alter approved specs to force green tests.
