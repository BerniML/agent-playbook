# Pattern: Lightweight human review backed by automated safety nets

## Problem

Line-by-line human review of 1,000+ line agent PRs does not scale: either the human becomes a bottleneck or review degrades into rubber-stamping. Conversely, letting agents auto-merge without human oversight invites silent architectural drift and scope creep.

## Mechanism

Replace manual line-by-line checking with **stacked automated gates + a structured review contract**:

1. **Mechanical safety nets (zero human effort per PR):**
   - Strict static typing (`pyright` strict / TypeScript `strict`) with no unreasoned `Any` or type ignores in core logic.
   - Enforced architectural boundaries (`import-linter` or equivalent, including custom pure-stdlib checks for core packages).
   - High branch coverage threshold (>= 90% in core, enforced in CI).
   - Property-based tests (`hypothesis` or equivalent) to uncover state combinations that hand-written specs omit.
   - Regression replays for every real bug found in execution.
2. **Clean-context AI code review before human eyes:** run a fresh-context code review pass prior to opening/finalizing the PR. Having no memory of implementation assumptions consistently catches crashes and invariant edge cases missed by the author session.
3. **PR description as the review summary:** require every PR description (kept current with the latest commit) to cover six fixed sections: *What & why*, *How it was built*, *Decisions*, *Deviations from the plan*, *Verification (commands + observed output)*, and *Hard-rule alerts*.
4. **Explicit human merge gate with commit pinning:** the agent posts the PR link and asks `"Merge this PR?"`. It merges **only** on an explicit yes in chat, verifying green CI and pinning the exact reviewed SHA (`gh pr merge N --squash --match-head-commit SHA`).

## Observed results

- Across 36 PRs in two milestones (35 autonomous, 1 assisted), median time from PR open to merge reached **~13 minutes** in Milestone 2 (~16,700 LOC added with ~10 hours of total human time) with **0 known escaped bugs** and **0 reworked PRs**.
- Clean-context reviews and property-based tests independently caught real pre-merge crashes (e.g., invalid spatial swaps across mismatched entity sizes, hook assertions firing on unrelated triggers, and simultaneous mutual-incapacitation edge cases).
- **Clean context vs same session (M3):** clean-context review caught 5 real bugs and 8 minor findings before merge — including a hash that depended on the interpreter's hash seed and would have broken multi-process simulation. On the only PR reviewed in the same session that wrote the code, 3 logic bugs escaped to human review while all 72 tests at the time passed. The reviewer's independence, not the test count, made the difference.
- **Sustained velocity on a new frontend stack (M4):** 7 autonomous PRs merged with a **~10-minute** median open-to-merge time, with clean-context review catching **7 real bugs** pre-merge (oversized-entity rendering, graphics-context leaks, invalid seed parsing, focus/`Enter` collision, and sticky hover highlights).

## Trade-offs

- **Silent plan deviations still happen:** when agents resolve minor plan gaps autonomously and list them under *Deviations from the plan*, a fast human review can miss subtle product calls unless deviations are tracked and audited at milestone closeout.
- **Manual-playtest bypass risk:** in repositories without branch protection, quick direct commits to `main` during live playtesting bypass clean-context review, omit `agent-log` entries, and easily reopen frozen scope. Keep even small post-playtest tweaks on a short-lived PR.
- **Requires upfront tooling investment:** strict typing, layer contracts, and spec runners must be set up in Milestone 0 before scaling autonomous PR velocity.
