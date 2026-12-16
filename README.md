# agent-playbook

Field-tested workflows, templates, and engineering patterns for building software with multi-agent coding setups (Claude + Gemini) under lightweight human review.

Everything in this repository comes from real milestones on private production-style codebases, backed by incident logs and per-milestone metrics rather than prompt theory. Patterns are promoted here only after surviving at least one milestone in practice.

## Core thesis

Coding agents fail predictably when left with vague specs, unchecked autonomy, or bloated context. Treating agent orchestration as a **software engineering and QA discipline** — rather than prompt craft — resolves most of those failure modes:

1. **Specs are immutable before code.** Human-approved executable scenarios act as the contract; agents cannot edit approved specs to make tests pass.
2. **Separate planning, auditing, and implementation.** A reasoning model plans; a different model family audits complex plans read-only; a faster model implements literally in a clean session from a single frozen plan.
3. **Mechanical safety nets replace line-by-line human review.** Strict static typing, architectural layer contracts, high branch coverage, property-based tests, and structured PR review summaries keep human review fast without losing control.
4. **Measure failures honestly.** Track stops, plan deviations, audit precision (`real / noise / rejected / escaped`), and rework per milestone so workflow changes are driven by observed bottlenecks.

## Workflow at a glance

```text
Milestone kickoff (auditor model, read-only)
  └─ Locks verifiable exit criteria, exclusions, and issue order
        │
        ▼
Issue planning (planner model)
  └─ Reads code map + targeted ranges → posts plan + draft specs
  └─ Technical uncertainty? → throwaway prototype first, only results go in the plan
        │
        ├─ Simple or already prototyped ───────────────┐
        │                                              ▼
        └─ Complex issue (gate) ──▶ Pre-audit (second model family, read-only)
                                      └─ Numbered findings (H1, H2…) + spec double-check
                                            │
                                            ▼
                                    Triage (planner model)
                                      └─ Verifies each finding against code/spec
                                      └─ Edits plan in-place (single source of truth)
                                      └─ Logs Real / Noise / Rejected / Pending
                                            │
                                            ▼
                              Human approval (freezes plan + specs)
                                            │
                                            ▼
                              Implementation (fresh session, isolated worktree)
                                └─ Follows frozen plan + self-contained code map
                                └─ Automated gates + clean-context code review
                                └─ Structured PR summary → explicit human merge yes
                                            │
                                            ▼
                              Milestone closeout (retro + metrics)
                                └─ Updates per-milestone table + promotes proven patterns
```

## Repository structure

| Directory | Purpose |
|---|---|
| [`templates/`](templates/) | Drop-in, domain-agnostic starting files: [`CLAUDE.md`](templates/CLAUDE.md), [`GEMINI.md`](templates/GEMINI.md), [`working-agreement.md`](templates/working-agreement.md), [`agent-log.md`](templates/agent-log.md), and [`technical-spike.md`](templates/technical-spike.md) (Go/No-Go). |
| [`skills/`](skills/) | Parameterized agent skills for [`plan-issue`](skills/plan-issue/SKILL.md), [`audit-plan`](skills/audit-plan/SKILL.md), and [`milestone-gate`](skills/milestone-gate/SKILL.md). |
| [`patterns/`](patterns/) | Engineering patterns extracted from real failures: [spec-as-code](patterns/spec-as-code.md), [throwaway prototype during planning](patterns/throwaway-prototype-planning.md), [cross-model pre-audit](patterns/cross-model-pre-audit.md), [context budget & handoffs](patterns/context-budget-and-handoffs.md), [lightweight human review](patterns/lightweight-human-review.md), [deterministic golden regression](patterns/deterministic-golden-regression.md), and [visual state verification](patterns/visual-state-verification.md). |
| [`evidence/`](evidence/) | Anonymized [per-milestone metrics](evidence/metrics.md) and concrete [failure → mechanism → result case studies](evidence/case-studies.md). |

## Snapshot of observed results

From four completed milestones on an anonymized private codebase (a pure-Python turn-based rules engine with deterministic simulation, executable YAML specs, and a local web client over an HTTP+JSON bridge):

| Milestone | PRs (`auto`/`assisted`) | Scale added / total | Human time | Median PR → merge | Mid-work stops | `rework` / `escaped-bug` / `spec-tamper` |
|---|---|---|---|---|---|---|
| M1 | 24 (23 / 1) | — / — / 217 approved specs | — | — | 6 (5 from plan gaps) | 0 / 0 / 0 |
| M2 | 12 (12 / 0) | ~16,700 LOC / 2,286 tests / 330 approved specs | ~10 h | ~13 min | 1 | 0 / 0 / 0 |
| M3 | 13 (11 / 2) + 3 tooling (assisted) | +10,635 / −849 LOC / 2,692 tests / 363 approved specs | ~12 h | ~14 min | 1 | 0 / 0 / 0 |
| M4 | 7 (7 / 0) + 2 ADR/docs (assisted) | ~8,560 LOC *(excl. generated/lockfiles)* / 2,763+ pytest, 117 Vitest, 44 E2E / 363 specs | — *(~25.5 h wall clock)* | ~10 min | 0 | 0 / 0 / 0 |

Full context, caveats, and unmeasured columns are documented in [`evidence/metrics.md`](evidence/metrics.md).

## Quick start for a new project

1. Copy [`templates/CLAUDE.md`](templates/CLAUDE.md), [`templates/GEMINI.md`](templates/GEMINI.md), [`templates/working-agreement.md`](templates/working-agreement.md), and [`templates/agent-log.md`](templates/agent-log.md) into your repository and replace the `<PLACEHOLDER>` fields.
2. Copy the skills you need from [`skills/`](skills/) into your agent skill directories (e.g. `.claude/skills/` for planner/implementer and `.agents/skills/` for the independent auditor) and fill in your repo slug and project commands.
3. Run `milestone-gate` (`kickoff`) before planning your first issue so exit criteria and exclusions are locked up front.
4. Update your `agent-log.md` summary table at each milestone closeout; prune any workflow step that does not pay for its friction.

## License

[MIT](LICENSE)
