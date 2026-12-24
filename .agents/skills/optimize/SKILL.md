---
name: optimize
description: Measure and improve speed, memory, size, throughput or running cost. Use when something is too slow, too large or too expensive, or when asked to profile or benchmark.
---

# Optimize

**Inputs:** the metric, the workload and the target. Propose them if the user gave none.

## Steps

1. Build a repeatable measurement of a realistic workload on a release build.
2. Record a baseline from several runs, with conditions and spread.
3. Explain what limits the number, and rule out that it measured something else.
4. Profile or trace to find what dominates the metric.
5. Change one thing that addresses it.
6. Measure again the same way. Revert the change if the gain is within the noise.
7. Repeat until the target is met or the remaining gains do not justify the complexity.

Give every cache, queue, buffer and retry a limit, and every cache a defined invalidation. Set or raise a budget only from a measured baseline or a stated requirement, and record the reason.

## Done when

- Results are unchanged, unless a loss was agreed.
- The report gives before, after, conditions, cause and cost in complexity.
