# Performance

**Scope:** time, memory, size, energy and running cost, including tokens.

## Required

- Choose the metric that matters to the project, and measure it before and after.
- Measure a realistic workload on a release build, several times. Report conditions and spread.
- Explain what limits a number, and rule out that it measured something else, before reporting it.
- Find the bottleneck with a profiler or trace before changing code.
- Put a limit on every cache, queue, buffer and retry.
- Set a budget only from a measured baseline or a stated requirement.

## Prohibited

- Performance claims without measurements.
- Optimizations that reduce clarity without a measured benefit.
- Caching without defined invalidation.
- Raising a budget without recording the reason.

## Verification

- Follow the `optimize` skill.
