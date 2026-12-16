# <PROJECT_NAME> — instructions for coding agents

<ONE_SENTENCE_PROJECT_SUMMARY>

- Roadmap and decisions: `docs/adr/` (closed ADRs override design notes).
- Operating agreement: `docs/working-agreement.md`. Read it before your first task.

## Core architectural rule

<STATE_YOUR_SINGLE_SOURCE_OF_TRUTH_INVARIANT — e.g. "The core domain package owns all business rules and state transitions; adapters, UI, and LLM layers propose actions and never bypass domain validation.">

## Repository layout

```text
<core_pkg>/    Pure domain logic. No I/O, no network, no imports from outer layers.
<adapters>/    API, CLI, or persistence adapters. Depend on <core_pkg>, never the reverse.
tests/         Unit, spec, property, and regression tests.
docs/          working-agreement.md, adr/, agent-log.md, code-map.md (generated).
```

Enforce dependency direction automatically (e.g. `import-linter`, `dep-cruiser`, or Go/Rust workspace boundaries).

## Commands

```bash
<INSTALL_CMD>                  # install toolchain and dev dependencies
<PRE_COMMIT_INSTALL_CMD>       # run ONCE from the main checkout — never from a worktree (hooks are shared)
<LINT_AND_FORMAT_CMD>          # linter + formatter check
<TYPECHECK_CMD>                # strict static typecheck
<LAYER_CONTRACT_CMD>           # architectural boundary check
<FAST_TEST_SUBSET_CMD>         # fast subset while iterating
<FULL_TEST_CMD>                # full suite (with coverage enforced in CI)
```

## Reading the code (context discipline)

Context is re-read on every model turn, so keep it small:
- Use a generated code map (`docs/code-map.md`) to locate modules and symbols.
- Read targeted line ranges (`grep -n`, `sed -n 'A,Bp'`) instead of dumping whole files with `cat`.
- Delegate broad exploration to a read-only subagent that returns conclusions, not raw file dumps.

## Hard rules

1. **Approved executable specs are immutable.** Human-approved spec files (`status: approved`) are the contract and must never be modified to make code pass. If an approved spec appears wrong, stop and comment on the issue/PR. Agents may write `draft` specs; promoting to `approved` or modifying an approved spec requires an explicit human order naming the spec IDs (recorded in the issue and quoted verbatim in the commit message).
2. **Never claim something works without running it.** "Tests pass" means you ran them and observed the output. Never pipe test commands into `| tail` or `| head` without `set -o pipefail` (piping masks non-zero exit codes).
3. **Ask before adding a dependency.** Justify purpose, alternatives, and license.
4. **Do not reopen closed decisions (ADRs).** If new evidence invalidates one, propose a superseding ADR.
5. **No secrets in code or logs.** Keep `.env` gitignored and `.env.example` up to date.
6. **One task = one branch = one PR.** Target <= ~1,500 changed lines (including tests, excluding lockfiles, generated files, and fixture data). Hard stop: if a task exceeds **1,750 changed lines** (same exclusions), stop and propose splitting before opening a PR. Squash merge.
7. **Never two agents on the same files.** Parallel work runs in separate git worktrees and separate areas.

## Engineering conventions

- Strict static typing; no untyped escape hatches in core logic without an inline justification.
- Determinism in core logic: inject RNG/clocks, avoid unordered set iteration in decision paths, and assert invariants loudly.
- Small functions, domain names, docstrings on public APIs, comments explain *why*. No dead code, no speculative abstractions, no `TODO` without an issue number.
- Profile before optimizing.

## Testing pyramid

| Level | Covers | Tool |
|---|---|---|
| Unit | Pure helpers and domain invariants | `<UNIT_TEST_RUNNER>` |
| Executable specs | Human-approved acceptance scenarios | `<SPEC_RUNNER>` |
| Property-based | Invariants across randomized inputs | `<PROPERTY_TEST_TOOL>` |
| Regression | Recorded replays of real bugs | `<REGRESSION_SUITE>` |

- Keep core branch coverage >= <TARGET_PCT>% (enforced in CI; run fast subset locally while iterating and full suite once on push).

### Verify in the real output channel

Green lint, types, unit tests, and E2E do not prove correctness when the defect is only visible somewhere else. Before opening the PR, check the channel where the change is actually observed, and report what you did and did not check:

- **UI / visual:** look at screenshots of forced states (inject synthetic state or intercept the network) at the target resolution, `<TARGET_VIEWPORT>`.
- **Performance:** compare interleaved A/B runs (`A B A B A B`) by median. Never decide on a single measurement or run benchmarks in parallel.
- **Validators / parsers / replays:** run a negative control. Corrupt the input by hand and confirm that the check fails.

## Git and PRs

- `main` is always green. Branch prefixes: `feat/`, `fix/`, `test/`, `docs/`, `refactor/`, `chore/`.
- Conventional Commits. Link `Closes #N`.
- Label every PR with `agent:autonomous` (no human steering during implementation) or `agent:assisted`, plus `model:<name>`.
- When an issue contains an approved plan, follow it literally. If the plan is wrong or incomplete, stop and comment on the issue instead of improvising.
- Run a clean-context code review before requesting human review.
- **The PR description is the review summary**, kept up to date with the latest commit:
  - What changed and why
  - How it is built and key decisions
  - Deviations from the issue plan (or `None`)
  - How it was verified (exact commands and results)
  - Hard-rule alerts (or `None`)
- Share the PR link in chat and ask: `"Merge this PR?"`. Merge **only** on an explicit yes in chat, after verifying the head commit matches what was reviewed, CI is green, and the PR is mergeable (`gh pr merge N --squash --match-head-commit SHA`), then delete the remote branch only after confirming `MERGED`.
- Record notable agent failures, surprises, or wins in `docs/agent-log.md`.
