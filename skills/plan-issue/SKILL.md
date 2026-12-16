---
name: plan-issue
description: Plan a milestone issue in a fresh session — verify milestone kickoff gate, draft the implementation plan and executable specs, optionally run a cross-model pre-audit with in-place triage, obtain human approval, launch an isolated implementer session, and hand off post-merge closeout.
argument-hint: "[issue number]"
---

# /plan-issue — plan a milestone issue

One planning session per issue: plan it, freeze the approved spec, launch implementation, and exit. Do not write production code in the planning session. Persistent cross-session state lives in the milestone coordination issue.

> Configure `<OWNER>/<REPO>`, `<IMPLEMENTER_MODEL>`, `<SPEC_RUNNER>`, `<FAST_TEST_CMD>`, and `<BOARD_UPDATE_CMD>` for your project before use.

## 0. Locate the issue and milestone coordination gate

Find the open coordination issue (title starting with `Coordination:` or equivalent) in the same milestone as issue `#N`:

```bash
gh issue view N -R <OWNER>/<REPO> --json title,state,labels,milestone,body,comments
gh issue list -R <OWNER>/<REPO> --state open --milestone "<MILESTONE_TITLE>" --limit 200 \
  --json number,title --jq '.[] | select(.title | startswith("Coordination:"))'
```

Stop and report if the issue has no milestone, no coordination issue exists, or the coordination issue body lacks **`## Approved kickoff`** (created by `milestone-gate kickoff`).

## 1. Read minimal context

- Read `docs/working-agreement.md` and `docs/code-map.md` (do not re-read `CLAUDE.md` if already in context).
- Read the coordination issue and target issue `#N` with body and comments.
- Read only the code ranges you need (`grep -n`, `sed -n 'A,Bp'`), never full files with `cat`.

Before planning, verify:
- **Dependencies:** never launch implementation until upstream dependencies are merged. Issues touching shared core files run serially.
- **Already approved:** if the issue already records human approval, skip to Step 4 (after confirming no active PR or branch exists).
- **Size:** if the change will clearly exceed ~1,500 lines (including tests, excluding lockfiles and data fixtures), propose splitting it first.
- **Technical uncertainty:** if the plan depends on something that reading the code cannot settle (end-to-end flow, integration, performance, new library), try that part in a scratch copy or ephemeral branch first. Put only verified conclusions and measurements in the plan, then discard the code. If the question is whether to do the work at all, propose a Go/No-Go spike instead of a plan.

## 2. Publish the plan and draft specs

Post one plan comment on `#N` containing:
- **Implementation plan:** exact files to create/edit, public interfaces, invariants, and test strategy. Run `grep -rn` for every symbol, event, or type being changed across all packages and `tests/` so no consumer is omitted.
- **Draft executable specs** (if applicable) marked `status: draft`. Before posting, validate every runnable draft spec with `<SPEC_RUNNER>` and explicitly flag any that depend on runner extensions in the plan.
- **Numbered human decisions**, each with an explicit recommendation (ambiguities, trade-offs, new dependencies, ADRs).
- **Single closing approval question** naming all spec IDs (if any): *"Do you approve the plan and its K specs (`id-1`, `id-2`…)?"*

In chat, share the comment link and a brief summary of open decisions. If the issue triggers the pre-audit gate below, include the recommendation and ready-to-paste audit prompt. Always close with the single approval question naming the spec IDs: the human either pastes the prompt into the auditor tool or replies directly. Wait.

### Pre-audit gate (complex issues)

An implementer following a flawed plan wastes a full cycle. Check whether the issue meets **any** criterion:
- includes executable specs or carries `needs-spec`;
- introduces a new package, public module, or API that later issues will build on;
- exceeds ~800 lines, splits into multiple issues, or touches core invariants / event hooks.

**Exception:** if a prototype already exercised the plan's uncertain parts, recommend skipping the audit and say what the prototype covered. This does not apply to a new package, public module, or API.

Otherwise, if any criterion matches, state which ones, recommend running `audit-plan` with a second model family **before** approving, and provide this ready-to-paste prompt:

```text
Run the audit-plan skill on issue #N of <OWNER>/<REPO>. The plan is in comment <COMMENT_URL>. Treat approved decisions (ADRs or issues: …) as input: do not reopen them unless they contradict primary specs or current code; if open decisions remain in the plan, assume my recommendations as baseline. Beyond the skill axes, check: (1) …; (2) …. Suggest at most 5 high-impact edge cases. Do not modify repository files. Post the report as a single comment on #N titled "Plan audit (<AUDITOR_MODEL>)".
```

Points `(1)…(5)` must be concrete, plan-specific risks (not generic skill axes). If no criterion matches or the exception applies, omit the audit prompt.

### Audit triage

When the human says the `Plan audit (<AUDITOR_MODEL>)` comment is posted:

1. Read it and **verify every finding (`H1`, `H2`…)** against actual code, primary specs, and `<SPEC_RUNNER>`. Recalculate any disputed specs independently.
2. **Edit the original plan comment in-place** (never after human approval), adding a top note pointing to `Post-audit adjustments`, to fold in every `Real` finding and updated `draft` spec — keeping a single source of truth for the implementer. Re-run `<SPEC_RUNNER>` on every added or modified spec.
3. Post a `Post-audit adjustments` comment with a table `ID | Finding | Verdict | Action` (`H1`, `H2`…) and the count (`real / noise / rejected`, plus `pending` if any):
   - `Real`: folded into the plan comment (state what changed).
   - `Noise`: one-line reason citing code or spec.
   - `Rejected`: reopens a closed decision or widens scope.
   - `Pending (Decision #X)`: cannot be settled unilaterally (ambiguous spec or product choice). Turn it into a numbered decision with a recommendation and **write the recommended option into the plan comment now** so the human approves exact text.
4. If the auditor's verdict was `Stop and revise plan` and the fixes deeply alter the design or add new specs, offer a bounded second audit pass covering only the diff; otherwise share the link to `Post-audit adjustments`, the count, and the single approval question with the updated spec ID list. Wait.

## 3. On human approval

- Approval always covers exact text the human has seen. If the human picks a non-recommended option on a decision that alters the plan or a spec, update the plan comment and re-ask before recording approval.
- Once confirmed, post an approval comment quoting the human's order verbatim, listing approved spec IDs (and final triage counts if pending decisions closed). **After approval is recorded, never edit the plan or approved specs.**
- Replace `needs-spec` with `agent-ready` (if present) and move the issue to `Ready`.

## 4. Launch the implementer

Once upstream dependencies are merged, launch an isolated implementer session (`<IMPLEMENTER_MODEL>`, fresh context, dedicated git worktree) with a self-contained brief containing:
- Issue `#N` and direct links to: the frozen plan comment (single source of truth), any upstream decision comments it builds on, `Post-audit adjustments` (if any), and the approval comment. Quote the human's approval order and approved spec IDs verbatim.
- Instruction to read the issue body and linked comments only (skip loading the raw `Plan audit` comment and never apply unaccepted audit findings).
- **Issue code map:** every file to edit or reuse with symbol signatures, approximate line ranges, and test models to follow — so the implementer reads by range (`grep -n`, `sed -n`) rather than dumping whole files.
- **Verification cadence:** run `<FAST_TEST_CMD>` while iterating; run the full suite once on `git push` (with adequate timeout). Coverage is enforced in CI.
- **Worktree hygiene:** branch from updated `origin/main`, never touch the main checkout, never run `pre-commit install` inside a worktree.
- **Stop-on-gap rule:** follow the frozen plan; if it is wrong, incomplete, or an approved spec appears invalid, stop and comment on `#N` instead of improvising or altering approved specs.
- **PR & merge protocol:** Conventional Commits, `Closes #N`, labels `agent:autonomous` + `model:<name>`, run clean-context code review, keep the PR description updated as the review summary (behavior, design, decisions, plan deviations, verification, hard-rule alerts), ask `"Merge this PR?"`, merge with `gh pr merge PR --squash --match-head-commit SHA` only after explicit yes + green CI, and run Step 5 immediately after merge.

Move `#N` to `In progress`, mark it in progress in the coordination issue, and end the planning session.

## 5. Post-merge closeout (run by the implementer right after merge)

First verify the PR state is `MERGED`, then:
1. Confirm `#N` is closed and moved to `Done`.
2. Post a short comment on the coordination issue with agent-log notes (notable failures, surprises, or wins). If `#N` went through `audit-plan`, always include the final `Post-audit adjustments` count (`real / noise / rejected`, one line per `Noise`) and whether implementation uncovered any plan gap the audit missed.
3. Update the coordination issue body concisely (merged, in progress, next up, follow-ups). Keep detailed issue decisions on their own issues.
