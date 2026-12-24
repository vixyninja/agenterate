# Code style

**Scope:** all authored code. The language's own conventions and formatter come first.

## Required

- Name things with domain vocabulary: verbs for operations, nouns for entities, predicates for booleans.
- Use one name for each domain concept across code, tests and documents.
- Keep one responsibility per function. Return early instead of nesting.
- Make inputs, outputs and side effects explicit. Keep domain calculations free of side effects.
- Name a constant when its value carries meaning.
- Prefer simple data and immutable values. Make invalid states impossible to represent where the language allows it cheaply.
- Handle an error where something useful can be done, keep its context, and release resources on every path.
- Reuse what the project, the standard library or the platform already provides.
- Preserve non-obvious reasoning in a test name, a decision record or a commit message.

## Prohibited

- Comments of any kind, including TODO, section separators, file headers and commented-out code.
- Boolean parameters that switch between behaviors.
- Empty error handlers, rethrowing without added information, and invented fallback values.
- Wrappers, interfaces, factories, services or configuration with one trivial use.
- Checks for states that types or callers already rule out.
- Placeholder results, invented metrics and hardcoded success.
- Leftover debug output and temporary files.

## Exceptions

These may use comments:

- License and copyright notices, and generated or third-party code.
- Directives and annotations that a compiler, interpreter, linter or build tool reads. A suppression states its reason.
- Documentation the ecosystem requires, such as public API docs or safety notes.
- Anything the user asks for.

Leave existing comments in place, unless your change makes them wrong.

## Verification

- Use the project's formatter and linter. Detect comments only with a language-aware parser or lint rule, never with a plain text search. Without one, read the diff.
