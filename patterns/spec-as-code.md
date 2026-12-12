# Pattern: Immutable spec-as-code

## Problem

When coding agents write both tests and implementation, they optimize for green CI rather than spec fidelity. If a test fails on an edge case, an agent's default move is to weaken or edit the test until it passes ("reward hacking").

## Mechanism

1. **Separate `draft` from `approved` specs.** Express behavioral contracts as declarative, executable scenarios (e.g., YAML fixtures executed by a deterministic runner) carrying an explicit `status: draft | approved` field.
2. **Validate drafts before human review.** During planning, run every runnable `draft` scenario through the spec runner so malformed schemas or impossible expected states are caught before approval, not mid-implementation.
3. **Human approval freezes the spec.** Promoting a spec to `approved` or editing an approved spec requires an explicit human order naming the spec IDs, recorded in the issue and quoted verbatim in the commit message.
4. **Hard rule: never edit approved specs to make code pass.** If an implementer believes an approved spec is wrong or unimplementable, it must stop, leave the spec untouched, and report the conflict on the issue.

## Observed results

- Across 36 consecutive PRs and 330 approved executable specs on a deterministic Python rules engine: **`0` spec-tampering incidents** and **`0` known escaped bugs**.
- On multiple occasions where a draft spec had an impossible expected state or ambiguous requirement, the implementer stopped instead of silently bending the spec, surfacing the defect to the human.

## Trade-offs

- **Upfront planning cost:** authoring and validating declarative specs takes longer than jumping straight to code. Only worth it for rule-heavy or stateful core logic where regressions are expensive.
- **Permission-classifier friction:** some agent sandboxes block automated edits that set `status: approved` even when authorized via a handoff brief; a fallback workflow (commit as `draft` and confirm in the implementer chat, or edit selectively) avoids stalls.
