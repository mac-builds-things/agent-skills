---
name: run-evals
description: Use when running agent evaluations, benchmarking agent quality, or checking whether a model/prompt change improved or degraded performance. Triggers on "run the evals", "benchmark this", "has this regression", "evaluate the agent".
---

## Overview

Evals are the ground truth for whether an agent change is actually better. The discipline is: measure before, change, measure after, compare honestly. Declare a win only when the numbers support it.

## Steps

1. **Identify the eval harness and scenario library.** Look for `examples/run_eval.py`, `evals/`, `scripts/eval.sh`, or a `make eval` target. If none exists, stop and flag it — you can't evaluate without a harness.

2. **Run the baseline.** Before making any changes, run the full eval suite:
   ```bash
   python examples/run_eval.py
   # or equivalent
   ```
   If the baseline is already failing for unrelated reasons, note it — don't proceed until you understand the existing state.

3. **Record baseline scores.** Capture per-scenario scores and per-criterion scores. Save them — you'll need exact numbers to compare later. Don't rely on memory.

4. **Make the change being evaluated.** Implement the model swap, prompt edit, tool change, or whatever is under test. Limit scope — evaluate one thing at a time where possible.

5. **Run evals again with the same scenarios.** Use the same eval harness, same scenario set, same judge configuration. Changing the measurement instrument while measuring is a common mistake.

6. **Compare results:**
   - Which scenarios improved? By how much?
   - Which scenarios regressed? By how much?
   - What is the weighted delta overall?
   - Are the differences within noise, or significant?

7. **Investigate regressions.** For any scenario that got worse, don't just note it — read the actual output. Ask: is the rubric right (did the rubric penalize something that's actually fine), or did the agent genuinely perform worse? Both happen.

8. **Produce an eval summary** with:
   - **Baseline scores**: per-scenario and aggregate
   - **Post-change scores**: per-scenario and aggregate
   - **Regressions flagged**: scenario name, delta, what went wrong
   - **Recommendation**: ship / hold / investigate further

## Stop condition

The eval loop is complete when you have before/after scores and a written recommendation. If you can't produce a recommendation, the evals didn't give you enough signal — say that explicitly rather than guessing.

## Never

- Don't declare a change an improvement without running the eval suite.
- Don't compare results across different scenario sets.
- Don't dismiss regressions as "acceptable" without reading the actual outputs that regressed.
- Don't run evals once and skip re-runs — flaky evals exist and outliers happen.
