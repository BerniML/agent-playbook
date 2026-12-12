# Pattern: Context budget and clean handoffs

## Problem

Agent coding sessions degrade in both cost and accuracy as context grows. On a 2,000+ test repository, unoptimized implementer sessions averaged ~56 model turns while context swelled from ~75k to ~300k tokens per call — inflated by full-file reads, redundant mandatory docs, unused MCP tool schemas (~22k tokens per turn), and running slow coverage suites ~5–6 times per session.

## Mechanism

1. **Generated code map + range reads.** Maintain a lightweight generated symbol/module map (`docs/code-map.md`). Instruct agents to locate symbols via the map and read only targeted line ranges (`grep -n`, `sed -n 'A,Bp'`), never full files with `cat`.
2. **Self-contained implementer briefs.** The planner already read the relevant files; instead of making the implementer rediscover them, the handoff brief includes an issue-specific code map (file paths, signatures, approximate line ranges, and model tests to mirror) and links only the specific comments needed (skipping raw audit threads).
3. **Disable unused tool schemas.** Explicitly deny unused MCP servers/tools in the implementer environment to reclaim static per-turn context overhead.
4. **Split local iteration from CI enforcement.** Run a targeted test subset (`pytest -q --no-cov -x tests/<area>`) while iterating; run the full suite **without coverage** once in a `pre-push` hook; leave slow branch-coverage instrumentation to CI.
5. **Isolated worktrees with shared-hook hygiene.** Run each implementer in a fresh session and dedicated `git worktree` (one task = one branch = one PR; never two agents on the same files). Install `pre-commit` hooks **once from the main checkout only** — running `pre-commit install` inside a worktree binds shared `.git/hooks` to that worktree's virtualenv and breaks hooks across the repo once the worktree is archived.
6. **Implementer-owned closeout.** Have the implementer perform issue/board closeout immediately after merge in the same turn, rather than relying on the earlier planning session (which has usually ended or been archived by the time the PR merges).

## Trade-offs

- **Slightly longer planning handoff:** writing a compact code map in the brief takes 1–2 extra minutes for the planner, paid back across dozens of implementer turns.
- **Strict discipline on doc links:** if a brief omits an upstream decision comment, a range-reading implementer will not stumble across it accidentally; the planner must explicitly link all prerequisite decision comments.
