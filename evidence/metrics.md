# Empirical metrics

Anonymized per-milestone metrics collected from a private engineering project using this playbook.

**Project profile:** pure-Python deterministic turn-based rules engine (`pyproject` + strict `pyright` + `ruff` + `import-linter` + `pytest` + `hypothesis` + YAML executable spec runner + CLI simulation harness). Single human engineer directing multi-agent planning, auditing, and implementation sessions.

## Per-milestone summary

Unmeasured cells are marked `—` rather than estimated retroactively. Per-issue token scraping was intentionally dropped in favor of coarse usage / monthly spend tracking.

| Milestone | PRs (`auto`/`assisted`) | LOC / Tests / Approved specs | Human hours | Median PR → merge | Mid-work stops / PRs with deviations | Pre-audit (`real`/`noise`/`escaped`) | Code review (bugs caught) | `rework` / `escaped-bug` / `spec-tamper` | Approx. usage / cost notes |
|---|---|---|---|---|---|---|---|---|---|
| M1 | 24 (23 / 1) | — / — / 217 | — | — | 6 / — | — *(not yet introduced)* | — | 0 / 0 / 0 | — |
| M2 | 12 (12 / 0) | ~16,700 / 2,286 / 330 | ~10 h *(over ~27 h wall clock)* | ~13 min | 1 / — *(noted qualitatively as recurring)* | — *(not yet introduced)* | 2 crashes caught pre-merge | 0 / 0 / 0 | ~56 turns/session; context grew ~75k→300k before optimization |
| M3 | 13 product (11 / 2) + 3 process/tooling (0 / 3) | +10,635 / −849 / 2,692 / 363 | ~12 h *(over ~49 h wall clock)* | ~14 min *(~11 min incl. tooling PRs)* | 1 / 8 of 13 | 28 *(+1 pending, decided by the human)* / 2 / 11 *(4 plans audited; 0 rejected)* | 5 bugs + 8 minor findings pre-merge | 0 / 0 / 0 | 4 plan pre-audits + 1 closeout full-code audit on a second model family; per-call spend not tracked |

**M3 notes.** Exit criterion met: the utility AI plays both sides with `0` illegal actions, and the Monte Carlo simulator runs 500 games per scenario in < 60 s (34 / 47 / 51 s with 4 processes; 106–145 s single-process) on an older Intel laptop with `python -O`. 3 issues were split during planning. Size was underestimated on all 5 AI/simulator PRs by +22% to +64%, almost entirely in test code. The closeout full-code audit (second model family) logged 6 real (4 latent) / 2 noise / 0 rejected.

## Key takeaways across milestones

1. **Plan quality dominated failure modes.** In M1, 5 of 6 mid-work stops came from plan `spec-gap` defects (missing files, invalid YAML specs, unmodeled intermediate states). Adding spec-runner validation to planning and `grep`-based consumer checks cut mid-work stops from 6 to 1 in M2.
2. **Fewer stops exposed silent deviations.** In M2, instead of stopping, implementers resolved omitted files (4 PRs) and minor ambiguities as declared PR deviations. That led directly to introducing the cross-model pre-audit gate (`audit-plan`) for M3.
3. **Once velocity stabilized, context overhead became the bottleneck.** Profiling M2 sessions revealed ~22k tokens/turn of unused MCP tool schemas, ~65 KB of redundant mandatory docs, and ~9-minute coverage runs executed ~5.6× per session — fixed via range reads, MCP pruning, and coverage-free `pre-push` hooks.
4. **Immutable specs held under pressure.** Across 36 PRs and 330 approved specs, agents recorded `0` attempts to silently alter approved specs to force green tests.
5. **Review context matters more than review effort.** In M3, clean-context code review caught 5 real bugs pre-merge, including a hash that depended on the interpreter's hash seed and would have broken multi-process simulation. On the single PR reviewed in the same session that wrote the code, 3 logic bugs escaped to human review while all 72 tests passed.
6. **A pre-audit does not replace probing the exit metric.** Of 11 findings the M3 pre-audits missed, 9 were code/test details (left to code review) and 2 were design gaps visible only by running the aggregate metric — e.g. a probe counted total wins while wins by the intended objective had silently dropped to 0%.
7. **Verify by reproducing, not by reasoning.** An auditor's "active bug" turned out latent after 360 seeded simulations, and a single benchmark run showed a false regression (61.5 s vs a 50.8 s median of 3 interleaved runs). Both severity claims and timings need a reproduction before they drive decisions.
