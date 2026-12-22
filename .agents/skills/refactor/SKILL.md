---
name: refactor
description: Restructure existing code without changing observable behavior. Use when asked to clean up, simplify, split, move, rename or deduplicate code.
---

# Refactor

**Inputs:** the code in question and the problem its structure causes.

**Rules:** `architecture`, `code-style`, `anti-slop`.

## Steps

1. Name the concrete problem. If there is none, say so and stop.
2. Confirm that tests cover the current behavior. Add missing ones first, and see them pass on the old code.
3. Change structure in small steps, running the relevant tests after each.
4. Keep error handling, validation and public contracts intact when moving code.
5. Update all callers and delete the old path. Leave no compatibility layer unless outside users depend on it.

Report bugs you find; do not fix them in the same change.

## Verification

- Every applicable project check, with existing test expectations unchanged.

## Done when

- The named problem is gone and behavior is unchanged.
- The result is simpler to read, not only different.
