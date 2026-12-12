---
name: audit-plan
description: Independently pre-audit a complex issue plan before human approval (specs, new package or shared API, > ~800 lines, issue splits, or core invariants) and double-check draft executable specs. Read-only on the repository.
---

# Plan pre-audit and independent spec double-check (read-only on repo)

Act as an independent second pair of eyes (a different model family from the planner) **before** human approval. **Never modify repository files or change any spec `status`.** The planner will verify every finding and classify it as `Real`, `Noise`, `Rejected`, or `Pending`: findings without exact `file:lines`, spec citations, or explicit calculations are useless.

**Approved decisions are input, not audit targets:** closed ADRs, referenced decision issues, and the milestone's `## Approved kickoff` block are only flagged if they contradict primary specs or current code. If the plan contains open human decisions, audit assuming the planner's recommendations as baseline (unless the prompt says otherwise). Never propose widening milestone scope.

> Configure `<OWNER>/<REPO>`, `<CORE_DIRS>`, and `<SPEC_RUNNER>` for your project before use.

## 1. Inputs to read

1. Issue `#N` with body and comments (`gh issue view N -R <OWNER>/<REPO> --json title,body,comments`). The prompt identifies the plan comment and lists 2–5 plan-specific risks.
2. Approved decisions cited by the plan (ADRs, decision issues) and the milestone coordination issue.
3. `docs/code-map.md`, `docs/working-agreement.md`, and relevant architecture/spec docs.
4. All affected modules across `<CORE_DIRS>`, `tests/`, and build/lint configuration (use long context to avoid missing downstream consumers).
5. Primary domain specifications referenced by the plan (if applicable).

## 2. Plan verification (catch `spec-gap`)

Target recurring failure modes from `docs/agent-log.md`:

1. **Missing files / consumers:** whenever types, events, error codes, or public functions change, check every consumer across all packages (especially exhaustive `match`/`switch` blocks, codecs, serializers, and `tests/`).
2. **Import cycles and layer contracts:** verify no new import creates a cycle or violates layer boundary rules.
3. **Affected existing tests:** identify existing tests or shared fixtures that assume the previous behavior.
4. **Internal inconsistencies:** counts (table vs. prose), boundary conditions (zero/empty values, limits, concurrent/shared state), and contradictions with `CLAUDE.md` or closed ADRs.
5. **Spec-runner compatibility** *(if the plan has executable specs)*: confirm every schema key exists in `<SPEC_RUNNER>` or is explicitly listed as an extension in the plan.

## 3. New packages and shared APIs

*Only if the plan introduces a new package, public module, or API that later issues will depend on:*

1. **Boundaries and contracts:** respects `CLAUDE.md` layer direction (uses only public core APIs, no out-of-band state mutation) and adds the corresponding layer contract or generated schema check where applicable.
2. **Determinism** *(if simulation, AI, or pure domain logic)*: all randomness/time injected; explicit tie-breaking (never relying on collection order); deterministic float aggregation; no iterating unordered sets in decision logic.
3. **Performance budget** *(if hot path or latency target)*: sanity-check the plan's budget against current code (estimate candidate count x evaluation cost).
4. **Right-sized extensibility:** supports what the immediate next milestone issue needs without rewriting the core, with no speculative abstractions beyond that.
5. **Verification and size:** proposed tests actually prove the issue's acceptance criteria, and total scope fits within ~1,500 lines per PR.

## 4. Independent spec double-check

*Only if the plan proposes executable specs; for each one:*

1. Read **only** the initial state, inputs/steps, and primary domain spec.
2. Compute expected outputs and final state independently **without anchoring on the proposed assertions**.
3. Compare against the draft spec and report only:
   - **Discrepancies** (with spec citation and step-by-step derivation).
   - **Missing high-impact edge cases** that warrant their own spec.

## 5. Output format

Write a concise report with **every finding tagged correlatively as `H1`, `H2`, `H3`…** across the entire report (preventing Markdown list resets and collisions with prompt risk numbers `(1)`, `(2)`):

1. **Quick verdict:** `Ready to approve` | `Approve with minor adjustments` | `Stop and revise plan`.
2. **Prompt risks:** short verdict per risk raised in the prompt (`OK` or reference to `Hn`).
3. **Plan gaps (`spec-gap`)** with exact `file:lines`.
4. **Spec table** *(only if the plan includes executable specs)*: `id` | `Verdict (OK / Discrepancy)` | `Detail`.
5. **Suggested edge cases** (at most 3–5, high impact only).

If the prompt asks to publish the report, post it as **one comment** on `#N` titled `Plan audit (<MODEL_FAMILY>)` (`gh issue comment N -R <OWNER>/<REPO> --body-file <TMP_PATH>`, keeping the temporary file outside the repository). Perform no other GitHub writes: no labels, board status changes, or follow-up comments.
