# Architecture

**Scope:** module boundaries, dependency direction, state and shared code.

## Required

- Derive structure from the project. Keep an established architecture unless the task is to change it.
- Choose the core data structures and their invariants before writing logic.
- Keep related behavior together, with one clear owner for each responsibility and piece of state.
- Let dependencies point one way: toward domain logic, away from input, output and frameworks.
- Prefer modules with a small interface that hides substantial behavior over many thin ones.
- Expose a small public surface, and use other modules only through theirs.
- Make side effects, resource lifetimes and error propagation visible at the boundary where they occur.
- Make operations that can be retried or interrupted converge on the same end state.
- Remove shared mutable state, for example by giving each worker its own copy, before adding locks or other coordination.
- Share code on its second real use, when both uses change for the same reason. Before that, prefer a little duplication.
- Record a long-lived decision in `docs/architecture/decisions/`. Routine choices need no record.

## Prohibited

- Dependency cycles, and access to another module's internals.
- Catch-all `utils`, `helpers` or `common` modules.
- Layers, interfaces, services or patterns without a current use.
- Splitting a system into services or packages without a measured or organizational need.

## Verification

- Use the project's own boundary or cycle check. If it has none, trace the imports you changed.
