---
name: review-change
description: Review a diff, branch or pull request for defects, broken project rules and unnecessary code. Use when asked to review or check changes. Reports findings and does not edit files.
---

# Review a change

**Inputs:** the change to review. Default to the whole branch compared with its base, including uncommitted changes.

**Rules:** those the routing table in `AGENTS.md` lists for the changed areas.

## Steps

1. Read the stated intent, then the whole diff.
2. Read enough surrounding code to judge each change, including callers of changed contracts.
3. Look for, in this order: wrong results, data loss, security and privacy, broken callers, missing tests, unnecessary code.
4. Inspect every test that was deleted, disabled or loosened. Report it unless the intended behavior changed.
5. Try to disprove each finding. Drop it if you cannot name an input or state that fails.
6. Skip whatever automated checks already enforce.

## Report

Order findings by severity. For each, give the file and line, the failing scenario and the smallest fix. Separate defects the change introduces from older ones. If nothing survives, say so and list what you did not check.

## Done when

- Every changed file has been read, and every finding has a concrete scenario.
