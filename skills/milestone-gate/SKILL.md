---
name: milestone-gate
description: Read-only milestone kickoff (challenge scope, lock verifiable exit criteria, exclusions, and issue order) and closeout (verify exit criteria, compile per-milestone metrics row, triage parked ideas, and flag patterns for playbook promotion).
---

# Milestone kickoff and closeout gate (read-only on repo)

Act as an independent scope and progress sparring partner (a different model family from the planner/implementer). **Never modify repository files or manage the issue board directly**: challenge scope, surface hidden traps before coding begins, and produce structured outputs ready to paste into the milestone coordination issue and `docs/agent-log.md`.

Keep tone direct and jargon-free (no OKRs, MoSCoW, or boilerplate user stories).

> Configure `<OWNER>/<REPO>` and `<PLAYBOOK_REPO>` for your project before use.

---

## Mode 1: `kickoff` (before planning the first issue of a milestone)

### 1. Read current state first

1. Roadmap / direction docs and closed ADRs.
2. `docs/code-map.md` and the specific modules/schemas the milestone touches.
3. Live backlog (`gh issue list -R <OWNER>/<REPO> --state open --limit 100 --json number,title,labels,milestone` and `gh pr list -R <OWNER>/<REPO> --state open`), plus details on open milestone issues.

### 2. Surface traps before slicing issues

Summarize briefly what crosses code + backlog + docs:
- **Hidden gaps in earlier layers:** capabilities assumed by the milestone exit criteria that do not yet exist.
- **Scope-creep risks:** issues or ideas that inflate the milestone or reopen parked decisions.
- **Stale criteria or hidden couplings:** outdated metrics, cross-issue file collisions, or loose ends from prior milestones.

### 3. Short decision round (4–6 questions max)

Ask only product/scope questions that block slicing the milestone. Each question must include:
- concise options (`A / B / C`);
- an **explicit recommendation** and the real cost/risk of picking the larger option.

Split dense design choices into a dedicated human-decision issue inside the milestone instead of stalling kickoff.

### 4. Deliverable: `## Approved kickoff` block

Once the human answers, output a ready-to-paste block for the milestone coordination issue:

```markdown
## Approved kickoff (YYYY-MM-DD, `milestone-gate kickoff`)

### Verifiable exit criteria
- [Concrete commands, metrics, or demos; nothing vague]

### Out of scope for <Milestone>
- [Explicit exclusions aligned with roadmap/ADRs]
- [Parked ideas left out]

### Order and dependencies
- **Prerequisites (loose ends):** …
- **Track A / B / C:** atomic issues (<= ~1,500 lines each), flagging `needs-spec` where specs are needed, separating human-decision issues, and serializing issues that share core files.
- **Closeout:** final issue carrying mandatory checklist (`audit-milestone`, `milestone-gate closeout`, update per-milestone metrics table in `docs/agent-log.md`, promote proven patterns and metrics to `<PLAYBOOK_REPO>`, and `milestone-gate kickoff` for the next milestone).
```

---

## Mode 2: `closeout` (at milestone retrospective)

### 1. Inputs to read

1. The milestone coordination issue (`## Approved kickoff` plus closeout comments and pre-audit counts).
2. Merged PRs for the milestone (`gh pr list -R <OWNER>/<REPO> --state merged --json number,title,labels,body,createdAt,mergedAt`) and `docs/agent-log.md`.
3. All open `idea` issues (`gh issue list -R <OWNER>/<REPO> --state open --label idea`).
4. Roadmap / scope docs.

### 2. Output (five concise sections)

1. **Exit criteria audit (no moving goalposts):** item-by-item verdict against the original `## Approved kickoff` (`Met` | `Partial` | `Dropped`, with evidence).
2. **Execution pulse and metrics row:**
   - Issues split or exceeding ~1,500 lines;
   - `agent:autonomous` vs. `agent:assisted` ratio;
   - Count of merged PRs that reported plan deviations in their PR review summary;
   - Aggregate `audit-plan` balance (`real / noise / escaped`) and code-review catches;
   - Recurring patterns in `docs/agent-log.md` worth fixing in the workflow;
   - A **ready-to-paste row** for `docs/agent-log.md` (`## Per-milestone summary`), leaving `Human hours` and `Approx. cost / usage` (rough calls/sessions or monthly spend — never per-issue token scripts) for the human to fill in.
3. **Mandatory `idea` triage:** table covering **every** open `idea` issue with a concrete recommendation (`Next milestone` | `Stay parked` | `Close`).
4. **Roadmap check:** confirm whether the next milestone still makes sense or propose specific cuts before running `kickoff`.
5. **Playbook promotion:** short list of templates, skills, or patterns that survived this milestone with empirical evidence in `docs/agent-log.md` and should be promoted to `<PLAYBOOK_REPO>` (reusable kit + case-study metrics).
