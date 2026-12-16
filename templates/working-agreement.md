# Working Agreement

How human and agents collaborate on `<PROJECT_NAME>`. Technical rules for agents live in `CLAUDE.md`; architectural decisions live in `docs/adr/`.

## Roles

- **Human:** owns product, scope, architecture trade-offs, spec approval, lightweight PR review, and final merge approval.
- **Agents:** plan, audit, implement, test, and maintain operational state. Agents do not widen scope or reopen closed decisions without asking. When requirements are ambiguous, agents stop and ask instead of guessing.

## Where things live

| Artifact | Location |
|---|---|
| Architectural decisions | `docs/adr/NNNN-title.md` |
| Agent rules | `CLAUDE.md` (and `GEMINI.md` for auditor role) |
| Backlog & task state | GitHub Issues + Projects |
| Agent failures, wins & metrics | `docs/agent-log.md` |
| Generated code map | `docs/code-map.md` |

Anything that matters beyond a single session lives in the repository or GitHub, never in chat memory.

## Cadence

- **Playable / verifiable milestones** (no artificial deadlines), each with a concrete exit criterion. Before planning the first issue of a new milestone, run `milestone-gate` (`kickoff`) with an independent model to lock verifiable exit criteria, explicit exclusions, and issue order in the milestone coordination issue (`## Approved kickoff`).
- **Prototype before planning the unknown.** If a plan depends on something that reading the code cannot settle, the planner tries that part in a scratch copy, puts only verified results in the plan, and discards the code. If the question is whether to do the work at all, run a Go/No-Go spike first.
- **Pre-audit gate for complex plans.** If an issue includes executable specs, introduces a new package or shared API, exceeds ~800 lines, splits into multiple issues, or modifies core invariants, the planner recommends running `audit-plan` with a second model family before approval and provides a ready-to-paste prompt. The auditor posts one comment; the planner verifies each finding (`Real`, `Noise`, `Rejected`, `Pending`), updates the original plan comment in-place before approval, logs the triage table, and re-asks for approval. Skip the audit when a prototype already exercised the plan's uncertain parts, unless the plan adds a new contract or shared API.
- **Parallel tracks only on disjoint areas.** Each active agent works in its own git worktree; never two agents on the same files.
- **`main` is always green.** No half-finished work on `main`.
- **Milestone closeout retro:** run `milestone-gate` (`closeout`) to verify exit criteria, update the per-milestone summary table in `docs/agent-log.md`, triage parked `idea` issues, check roadmap direction, and promote proven templates/patterns and metrics to your shared playbook before starting the next milestone.

## Unit of work

**One task = one issue = one branch = one PR.** Target <= ~1,500 changed lines (including tests, excluding lockfiles and data fixtures). Squash merge.

An issue is **Done** when:
- CI is green (lint, strict typecheck, layer contracts, full test suite, coverage);
- automated tests verify the new behavior;
- the change was checked in its real output channel (see `CLAUDE.md`, *Testing pyramid*);
- docs are updated if a public contract or decision changed;
- a clean-context code review ran;
- the PR description summarizes behavior, decisions, plan deviations, verification, and hard-rule alerts, up to date with the last commit;
- the human has reviewed that summary and explicitly approved the merge in chat.

## Measuring agents

- Label every PR `agent:autonomous` or `agent:assisted` and `model:<name>`.
- Log notable failures and wins in `docs/agent-log.md` (rework, escaped bugs, spec tampering attempts, plan gaps, misestimates, process friction).
- At each milestone closeout, append one row to the per-milestone summary table in `docs/agent-log.md` (PR counts, human hours, median time to merge, mid-work stops, PRs with plan deviations, pre-audit real/noise/escaped counts, code-review catches, and approximate usage/monthly cost — no brittle token-scraping scripts).
