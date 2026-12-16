# Technical spike: <TITLE>

> Copy into the spike issue. Fill in sections 1–4 **before** measuring anything. The spike produces a decision, not production code.

**Timebox:** <HOURS> · **Environment:** <OS, VERSIONS, HARDWARE> · **Code location:** <EPHEMERAL BRANCH OR SCRATCH DIRECTORY>

## 1. The question

<ONE question with a yes/no answer. If there are two, open two spikes.>

## 2. Go/No-Go thresholds

Fixed before the first measurement. If one has to change later, record the old value, the new value, and why.

| Metric | How it is measured (exact command) | Go | No-Go | Result |
|---|---|---|---|---|
| <METRIC> | `<COMMAND>` | <= <NUMBER> | > <NUMBER> | |

## 3. Beware of false positives

How could this spike pass, or fail, for the wrong reason? Answer every row.

| Source | Question | How it is ruled out |
|---|---|---|
| Environment isolation | Is it using a tool, runtime, or variable from the developer machine that the target lacks? | |
| Paths | Is it loading the artifact under test, or a copy from the source tree? Are symlinks counted twice? | |
| Cache | Does a cold run give the same result as a warm one? | |
| Processes | Are there leftovers from earlier runs? Does the process scan match the measuring script itself? | |

> **Suspect the measuring script first.** In infrastructure spikes, the first failures are often bugs in the script and not in the system under test. Confirm each red result by a second, independent method before recording a No-Go.

## 4. Negative control (mandatory)

Break the system on purpose and show that the check fails. A check that has never failed proves nothing, above all when the expected result is zero ("0 errors", "0 leaks").

- **What is broken on purpose:** <E.G. DISABLE THE CLEANUP STEP>
- **Expected failure:** <WHAT THE CHECK MUST REPORT>
- **Observed:** <OUTPUT>

## 5. Verdict and human decision

- **Agent's verdict:** <GO / NO-GO / INCONCLUSIVE>, judged only against section 2.
- **Not tested:** <PLATFORMS, SCALES, OR CASES LEFT OUT>
- **Recommendation:** <ONE SENTENCE>
- **Human decision:** <DECISION, DATE, LINK>. A Go does not approve the follow-up work, which needs its own issue.
