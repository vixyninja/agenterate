---
name: optimize
description: Measure and improve speed, memory, size, throughput or running cost. Use when something is too slow, too large or too expensive, or when asked to profile or benchmark.
---

# Optimize

**Inputs:** the metric, the workload and the target. Propose them if the user gave none.

**Rules:** `performance`.

## Steps

1. Build a repeatable measurement of a realistic workload.
2. Record a baseline from several runs, with conditions and spread.
3. Profile or trace to find what dominates the metric.
4. Change one thing that addresses it.
5. Measure again the same way. Revert the change if the gain is within the noise.
6. Repeat until the target is met or the remaining gains do not justify the complexity.

## Verification

- Existing tests pass, and results are unchanged unless a loss was agreed.

## Done when

- The report gives before, after, conditions, cause and cost in complexity.
