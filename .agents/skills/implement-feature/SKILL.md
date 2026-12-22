---
name: implement-feature
description: Implement new behavior or extend existing behavior. Use when asked to add, build or support something.
---

# Implement a feature

**Inputs:** the expected behavior and how to tell that it works.

**Rules:** `architecture`, `code-style`, `testing`, `anti-slop`, plus those the routing table in `AGENTS.md` lists for the affected area.

## Steps

1. Restate the behavior as checkable outcomes. Ask only if different readings lead to different work.
2. Find the closest existing feature and follow its structure. If there is no precedent and the design is costly to reverse, compare two or three small prototypes, then delete them.
3. List what the change reaches: callers, tests, configuration, docs.
4. Write a failing test for the main outcome.
5. Implement the smallest version that passes, reusing existing code.
6. Add tests for boundaries and failures.
7. Remove anything the outcomes do not need.

## Verification

- Every applicable project check.
- Exercise the behavior the way its user would: run the program, call the interface or inspect the output.

## Done when

- Each outcome from step 1 is demonstrated.
- Options and extensions left out are named in the report, not built.
