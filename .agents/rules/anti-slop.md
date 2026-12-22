# Anti-slop

**Scope:** every change, especially generated ones.

## Required

Before finishing, ask of each addition:

- Did the task require it? Can it be deleted or simplified?
- Does the project, the standard library or the platform already do it?
- Is the abstraction needed today, by more than one caller?
- Could a check enforce this instead of a sentence?

Report incomplete work as incomplete.

## Prohibited

- Unrequested features, rewrites, renames, options and formatting changes.
- Interfaces, factories, adapters, services or configuration with one trivial use.
- Checks for states that types or callers already rule out.
- Placeholder results, invented metrics and hardcoded success.
- Tests that cannot fail.
- Documents that restate code, record a finished task or have empty sections.
- Leftover debug output and temporary files.
- Praise, filler, repeated summaries and claims without evidence.

## Verification

- Read the full diff once, looking only for things to remove.
