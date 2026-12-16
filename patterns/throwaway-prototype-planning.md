# Pattern: Throwaway prototype during planning

> Status: WIP. Small sample, see the footnote.

## Problem

A plan that has never been executed is a guess about anything the codebase cannot answer by reading: how a new library behaves, whether an end-to-end flow is stable, how long something takes. The implementer then finds the wrong guess halfway through and either stops or deviates.

## When to use it

Before approving the plan of a task with real technical uncertainty: end-to-end flows, integrations, performance targets, or a library nobody has used in the project.

Skip it when reading the code settles the question. If the answer decides whether the work happens at all, run a [technical spike](../templates/technical-spike.md) instead.

## Mechanism

1. **Name the uncertain part.** Write down the one or two claims the plan depends on and cannot prove by reading.
2. **Try only that part in isolation.** Use a scratch copy or an ephemeral branch, never the main checkout. Skip polish, full test coverage, and review.
3. **Measure what the task will be judged on.** Run the real acceptance check or exit metric, not a proxy that is easier to compute.
4. **Move only verified results into the plan.** Include conclusions, measured numbers, the exact commands, and any fixed inputs (seeds, fixtures, versions). Mark anything still unproven as an assumption.
5. **Discard the code.** The implementer starts clean from the plan. Prototype code never reaches the PR, where it would arrive without tests or review.

## Observed results

Three tasks planned this way shipped with 0 plan deviations and no external plan audit.[^1]

## Trade-offs

- **Longer planning:** worth it when a wrong guess would cost an implementation cycle.
- **Pull towards keeping the code:** if the prototype looks good enough to merge, the plan is still what gets handed over.
- **Covers only what it ran:** a prototype says nothing about consumers or contracts it did not touch. See [when to audit](cross-model-pre-audit.md#when-to-audit-and-when-to-skip).

[^1]: A simulation harness (M2, before the audit gate existed), a full end-to-end suite, and a core bug fix (both around the M4 closeout, audit skipped). The tasks were not randomly chosen and there was no control group.
