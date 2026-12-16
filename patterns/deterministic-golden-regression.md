# Pattern: Deterministic golden regression and noise-aware benchmarking

## Problem

Refactors, format migrations, and performance work on a deterministic simulator are supposed to change nothing observable. "All tests still pass" is weak evidence of that: unit tests and specs pin chosen states, not whole runs. Two more traps make the before/after comparison lie:

- **A contaminated baseline.** The "before" run silently imports code from the agent's half-edited working tree.
- **Noisy timing.** On a shared laptop, run-to-run variance is large enough to fake a regression or hide a real gain.

## Mechanism

1. **Golden runs compared by hash.** Run complete seeded simulations on the baseline and on the change, serialize the full output (event log / replay) canonically, and compare a SHA-256 digest per seed. A single differing byte fails the check. This requires strict determinism: explicit seeds, stable iteration order, and nothing that depends on the interpreter's hash randomization (`PYTHONHASHSEED`), wall-clock time, or process scheduling.
2. **Baseline from a clean `git archive`, not the worktree.** Export `main` to a temporary directory (`git archive main | tar -x -C "$tmp"`) and run the baseline from there. A `spawn`-based process pool re-imports modules from disk in every child, so a baseline launched from the agent's worktree can pick up half-edited code.
3. **Interleaved A/B with medians for performance.** Alternate baseline and candidate runs (`A B A B A B`), at least 3 of each, and compare the median wall time plus CPU time. Never decide on a single run. Treat differences smaller than the observed run-to-run spread as noise unless CPU time confirms them.
4. **Freeze the golden set in the plan.** Seeds, scenarios, and the expected outcome ("byte-identical" or "intentionally changed because …") are part of the approved plan, like an executable spec.
5. **Prove the check can fail.** Alter one recorded run by hand and confirm that the comparison rejects it. Without this negative control, a check that compares nothing also passes.

## Observed results

- **M3:** a replay-format migration was validated byte-identical on 100/100 seeds, and a performance optimization produced identical output on 200 seeds.
- **Determinism is a reviewable property:** clean-context review caught a hash that depended on the interpreter's hash seed — it would have made multi-process runs diverge from single-process ones.
- **Noise was real:** on an older Intel laptop, runs varied by ±10% to ±25% under load. One single run took 61.5 s while the median of 3 interleaved runs was 50.8 s — a false regression against a < 60 s exit criterion. Gains of 3–5% were only visible with interleaved A/B and CPU time.
- **Exit criterion met:** 500 simulated games per scenario in 34 / 47 / 51 s with 4 processes (106–145 s single-process), `python -O`.

## Trade-offs

- **Brittle by design:** any intended output change (e.g. a new event field) invalidates the golden hashes. Regenerate them only with explicit approval and a stated reason, as with approved specs.
- **Determinism discipline:** sorted iteration, explicit seeds, and no `hash()`-dependent ordering add friction to everyday code.
- **Benchmark time:** interleaved A/B costs 6+ runs per comparison. Reserve it for changes whose goal is performance or that touch hot paths.
