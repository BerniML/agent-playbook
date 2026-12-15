# Pattern: Cross-model pre-audit with in-place triage

## Problem

Fast implementer models execute plans literally. In practice, the single highest-cost failure mode is a `spec-gap` in the plan itself: omitted downstream consumers, subtle formula bugs, zero-division edge cases, or import cycles. Asking the same model family to self-review its own plan misses correlated blind spots.

## Mechanism

Gate complex issues (executable specs, new packages or shared APIs, > ~800 LOC, issue splits, or core invariant changes) through a four-step loop before human approval:

1. **Targeted audit prompt (Planner — Model Family A):** lists 2–5 concrete, plan-specific risks (not generic checklist items) and marks closed ADRs/decisions as fixed input so the auditor does not re-litigate settled choices.
2. **Read-only independent audit (Auditor — Model Family B):** reads the plan, relevant modules, and specs with long context; outputs correlatively tagged findings (`H1`, `H2`, `H3`…) plus an independent calculation of any draft specs; publishes a single comment on the issue with no other repository or tracker writes.
3. **Adversarial triage & single source of truth (Planner — Model Family A):** verifies every finding against real code and specs (auditors hallucinate too), classifies each as `Real`, `Noise`, `Rejected`, or `Pending (Decision #X)`, and **edits the original plan comment in-place before human approval**. For `Pending` findings, the planner writes its recommended option into the plan so the human always approves exact, already-seen text. Once approved, the plan is frozen.
4. **Closeout calibration (Implementer):** at PR merge, records the final `real / noise / rejected` count (with a one-line reason per `Noise`) plus any plan gap discovered during implementation that the audit missed (false negatives).

## Why in-place plan edits matter

Leaving accepted fixes as prose deltas in a separate "adjustments" comment forces literal implementers to mentally patch two comments — and loading the full issue thread pulls raw `Noise`/`Rejected` findings from the auditor into every turn's context. Updating one canonical plan comment before approval eliminates both split-brain instructions and context pollution.

## Observed results

- **M3 (first milestone with the gate):** 4 plans audited → 28 `real` (+1 `pending` decided by the human) / 2 `noise` / 0 `rejected` / 11 `escaped`. High precision: almost every finding survived adversarial triage.
- **M4 (web client + local HTTP/JSON bridge):** 6 plans audited → **41 `real` / 0 `noise` / 0 `rejected` / 21 `escaped`**. Combined across M3–M4 (10 plans): **69 `real` / 2 `noise` / 0 `rejected`**.
- **What escaped:** in M3, 9 of 11 misses were code/test details caught by code review and 2 were design gaps visible only when running the aggregate exit metric. In M4, the 21 misses were overwhelmingly runtime/DOM/graphics-library quirks (focus collisions, `1280×800` clipping, PixiJS v8 `addChild()` on empty layers) plus one case of `main` drifting between parallel plans.
- **Closeout audit of the whole codebase** (same second model family, M3): 6 `real` (4 latent) / 2 `noise` / 0 `rejected`. One finding reported as an "active bug" proved latent once reproduced with 360 seeded simulations; the only apparent trigger was a legitimate state.

**Caveat:** static plan audits excel at contracts, types, edge cases, and missing consumers, but they do not replace probing the exit metric with real runs, inspecting forced-state UI screenshots, or clean-context code review. When planning issues in parallel, re-check `main` for protocol drift before launching implementation. Triage should also reproduce severity claims rather than reason about them.

## Trade-offs

- **Human-in-the-loop copy/paste:** deliberately manual (no automated API loop between models) to avoid unbounded ping-pong, extra API dependencies, and silent scope drift.
- **Only pays off on complex plans:** skipping the gate on small, localized issues prevents unnecessary latency. Measuring `real / noise / escaped` per milestone lets you tighten or drop the gate based on evidence.
