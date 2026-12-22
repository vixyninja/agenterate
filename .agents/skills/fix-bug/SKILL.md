---
name: fix-bug
description: Diagnose and fix incorrect behavior, a crash, a regression or a failing test. Use when something that should work does not.
---

# Fix a bug

**Inputs:** expected behavior, actual behavior, and steps or data that show the difference.

**Rules:** `testing`, `code-style`, plus those of the affected area.

## Steps

1. Reproduce the failure. If you cannot, report what you tried and what information is missing.
2. Trace from the symptom to the first wrong value or decision. State the cause in one sentence, with evidence.
3. Write a test that fails because of that cause.
4. Search every caller of the code at fault, and fix it once where the cause is.
5. After two failed fixes, stop. Write down the assumption they shared and test it directly before trying a third.
6. Search for the same mistake elsewhere. Fix it if it is the same defect; otherwise report it.

Do not add a guard at the symptom, a retry or a wider type to hide the cause.

## Verification

- The new test fails before the fix and passes after it.
- Every applicable project check.

## Done when

- The original reproduction works.
- The report states the cause, the fix and any related risk.
