# Case studies (Failure → Mechanism → Result)

Real incidents from `agent-log.md` on an anonymized pure-Python deterministic rules engine that drove specific rules in this playbook.

---

### 1. Invalid draft specs discovered mid-implementation

- **Failure:** In M1, multiple issues reached implementation with malformed YAML specs or impossible expected states (e.g., an expected flag that could not be `true` under the rules, or a missing `events` key). Implementers stopped and blocked awaiting human intervention.
- **Mechanism:** Added a mandatory validation step in `plan-issue`: the planner must load and execute every runnable draft spec through the spec runner *before* posting the plan for approval.
- **Result:** Mid-work stops dropped from 6 in M1 to 1 in M2 (and the single M2 stop was a genuine domain edge case surfaced by Hypothesis, not a broken spec).
- **Trade-off:** Adds 1–2 minutes to planning; requires the planner to distinguish runnable specs from those waiting on planned runner extensions.

---

### 2. Missing downstream consumers across 4 PRs in a single milestone

- **Failure:** In M2, four separate plans omitted files that had to change when core events or APIs evolved (an exhaustive `match` on domain events in a text renderer, a replay module, an import-cycle split, and an unintended trigger consumer). Implementers fixed them autonomously and declared them as deviations — bypassing pre-implementation review.
- **Mechanism:** Two layers: (a) mandatory `grep` consumer check in `plan-issue`, and (b) a cross-model pre-audit gate (`audit-plan`) for complex issues, paired with in-place plan edits during triage so implementers read one frozen source of truth.
- **Result:** On the first complex M3 plan audited (a ~1,400-line new AI package + split core issue), the cross-model audit caught a `ZeroDivisionError` on zero-value targets, a broken scoring tie-break, a movement-vs-pass score inversion, and an expensive candidate-generation call inside an inner loop — all before writing a line of code.
- **Trade-off:** Extra manual copy/paste step on complex issues; efficacy is now tracked per issue (`real / noise / rejected / escaped`) to verify it continues paying off.

---

### 3. Clean-context review and property tests catching pre-merge crashes

- **Failure:** Implementation sessions passed unit tests and approved specs while missing crashes triggered by non-obvious combinations (an entity-swap action failing across mismatched entity sizes because property tests used uniform sizes; an assertion firing on unrelated event hooks; an area effect simultaneously incapacitating both teams).
- **Mechanism:** Mandatory clean-context code review prior to PR summary, plus Hypothesis property-based tests on every core domain issue.
- **Result:** 2 crashes caught pre-merge in M2 by clean-context review and 1 mutual-incapacitation bug caught on the first run of a property test; `0` known escaped bugs across 36 merged PRs.
- **Trade-off:** Property tests take longer to design well (weak generators miss mismatched-size cases) and slightly increase local run time.

---

### 4. Context bloat and slow test loops dominating session cost

- **Failure:** At M2 closeout, session inspection showed ~56 turns per implementer with context growing from ~75k to ~300k tokens/turn: ~22k tokens of unused MCP schemas per call, ~65 KB of redundant mandatory docs, and a ~9-minute coverage-enabled test suite executed ~5.6× per session (compared to ~2.25 min without coverage).
- **Mechanism:** Denied unused MCP tools (~15k tokens/turn saved), stripped redundant doc reads from briefs, enforced code-map + line-range reads, switched iteration to targeted test subsets, moved coverage enforcement exclusively to CI, and ran coverage-free `pytest` once in `pre-push`.
- **Result:** Immediate reduction in static per-turn overhead and local test wait time without weakening CI coverage gates (>= 90% branch coverage).
- **Trade-off:** Implementer briefs must be self-contained and explicitly link every required upstream decision comment.

---

### 5. Shared `.git/hooks` broken by archiving a worktree

- **Failure:** After archiving completed M2 agent sessions and deleting their git worktrees, `pre-commit` broke across the entire repository because one implementer had run `pre-commit install` inside its worktree, pointing the shared `.git/hooks` script at a now-deleted `.venv`.
- **Mechanism:** Explicit prohibition in `CLAUDE.md`, `GEMINI.md`, and implementer briefs: install `pre-commit` hooks once from the main checkout only, never from a worktree.
- **Result:** Zero recurrence once added to the brief template.
- **Trade-off:** None — pure operational invariant.

---

### 6. Unupdated milestone tracking when planning sessions expired

- **Failure:** At the end of both M1 and M2, the final issue's merge left the milestone coordination issue stale because the planning session had already ended before the PR merged.
- **Mechanism:** Transferred post-merge closeout (closing/moving the issue, posting agent-log notes, updating the coordination issue body) to the implementer immediately after merge in the same turn.
- **Result:** Eliminated the handoff gap between merge and tracker state.
- **Trade-off:** Slightly lengthens the implementer's final turn after merge approval.

---

### 7. An auditor's "active bug" that was latent

- **Failure:** At M3 closeout, a full-code audit by a second model family reported one finding as an *active* bug — reachable in normal simulation — based on reading the code. Taken at face value, it would have been prioritized as an urgent fix to already-merged code.
- **Mechanism:** Instead of reasoning about reachability, the planner reproduced it: 360 seeded simulations instrumented to detect the condition. The only apparent occurrence was a legitimate state (an incapacitated entity), not the bug. Triage now requires a reproduction before accepting a severity claim.
- **Result:** The finding stayed `real` but was reclassified as latent. Closeout audit tally: 6 `real` (4 latent) / 2 `noise` / 0 `rejected`.
- **Trade-off:** A reproduction costs a seeded batch and a temporary probe; worth it only when the claimed severity would change priority.
