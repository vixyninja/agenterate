# Testing

**Scope:** what to test and how.

## Required

- Test observable behavior through public contracts, at the lowest level that can show the failure.
- Cover boundaries, invalid input and failure paths. Add concurrency, cleanup, locale, time and precision where they matter.
- When something must hold for every input, also test it with generated inputs and record the seed.
- Take expected values from an independent source, not from the code under test.
- Take the behavior of a mock from a recorded response, the dependency's documentation or a contract test.
- Reproduce a bug with a failing test before fixing it, when practical.
- Control time, randomness, environment and ordering.
- Name a test after the behavior it protects.
- Where automated tests do not fit, such as hardware, content or infrastructure, define a repeatable check and record its result.

## Prohibited

- Tests of implementation details, of third-party internals, or of mocks alone.
- Snapshots that no reviewer would read.
- Fixed sleeps; wait for a condition.
- Rerunning a flaky test until it passes. Treat it as a bug.
- Coverage targets. Use coverage to find untested risk.
- Weakening an assertion to get a pass.

## Verification

- Break the code on purpose once to see a new test fail.
