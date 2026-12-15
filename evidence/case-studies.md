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

---

### 8. Visual and layout bugs passing full lint, typecheck, unit, and E2E suites

- **Failure:** Across 4 M4 frontend PRs (PixiJS v8 + DOM HUD), 4 severe visual/runtime bugs slipped past `Biome`, strict `tsc`, 117 Vitest tests, and 44 Playwright E2E tests: an unpainted status indicator, badges obscuring HP bars, panels clipped below the fold at `1280×800`, and a `Container.addChild()` runtime crash on an empty layer.
- **Mechanism:** Added a forced-state screenshot step before opening UI PRs: patch snapshots via Playwright `page.route` to render rare combinations at `1280×800` across both WebGL and Canvas 2D, inspect visually, and discard the temporary binaries before squash-merging.
- **Result:** All 4 bugs were caught and fixed pre-merge with zero post-merge visual rework.
- **Trade-off:** Adds 2–3 minutes of visual inspection per UI PR, without the brittleness of pixel-diff snapshot suites.

---

### 9. Measurement-script bugs masquerading as infrastructure spike failures

- **Failure:** During a cross-platform Python packaging spike (Windows + Linux CI without Python installed), the first 3 CI runs failed with apparent No-Go results — including an inflated 230 MB Linux bundle size. All 4 failures turned out to be bugs in the verification script itself (`os.walk` following symlinks and double-counting shared libraries; the process scanner matching its own `check.py`).
- **Mechanism:** Verified every red metric directly (switching to `lstat` revealed 133 MB) and added a mandatory **negative control** (running the launcher *without* the stdin-EOF watchdog to prove orphan detection actually triggers when broken).
- **Result:** Turned an apparent No-Go into a clean, credible Go (0 orphans across 20 forced kills per OS, byte-identical deterministic output).
- **Trade-off:** Requires writing one extra failing-path test per spike harness.

---

### 10. Piped test commands masking failures and soft size limits

- **Failure:** Two minor discipline gaps surfaced in M3–M4: (a) an implementer ran `cmd1 && cmd2 | tail` without `pipefail`, which hid a failing E2E test and let a broken commit get pushed; (b) two PRs (~1,640 and ~1,700 LOC) skipped the stop-and-split rule because the prompt said "clearly exceeds ~1,500 lines" without defining a hard numeric cutoff.
- **Mechanism:** Prohibited exit-code-masking pipes (`| tail`/`| head` without `set -o pipefail`) in agent instructions and replaced the soft size wording with a concrete numeric stop threshold (`> 1,750` changed lines excluding lockfiles and generated files).
- **Result:** Removes ambiguity for literal implementer models without adding process overhead.
- **Trade-off:** None.
