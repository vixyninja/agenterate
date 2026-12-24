# AGENTS.md

## Project

Not specialized yet. Run the `initialize-project` skill to replace this section with the project's purpose, stack, commands, map and invariants. Until then, assume no language, framework, build or test command.

## Rules for every task

- Explicit user instructions and existing project conventions take precedence over this file.
- Write no comments in new code. The exceptions are in `code-style`.
- Make the smallest complete change. Leave unrelated code, names and formatting alone.
- Add no feature, abstraction, option, dependency or file that the task does not need.
- Never weaken, narrow or skip a check to make it pass. Fix the cause or report it.
- Never commit secrets, print their values or send private project data to an outside service.
- Do not commit, push, publish, deploy or run destructive Git commands unless asked.
- Before a requested cleanup deletes uncommitted or untracked work, or ignored files that cannot be regenerated, list those files and wait for a yes.
- Keep each commit to one logical change and follow the existing message style. Use Conventional Commits if there is none. Add no AI attribution.
- Write code, identifiers and repository documents in English unless the project does otherwise. Talk to the user in their language.

## Working method

1. State the outcome to yourself. Ask only when readings lead to different results, or when a step needs authorization or cannot be undone.
2. Search first, then read the relevant sections. Do not read lockfiles, dependencies, generated files or whole directories.
3. Load only the rows below that match the task.
4. Follow the closest existing pattern in the project.
5. Run the narrowest relevant check while working, and every applicable check at the end. Keep output short.
6. When a manual step or a correction comes up a second time, turn it into a script, check or test that others can rerun.
7. Read the final diff and delete what the task did not need.

Plan in writing only when a change spans several components or carries real risk. Then list acceptance criteria and split the work into parts that can each be verified.

## Context routing

Rules are in `.agents/rules/<name>.md`, skills in `.agents/skills/<name>/SKILL.md`.

| Task                                         | Skill                | Rules                     |
| -------------------------------------------- | -------------------- | ------------------------- |
| Set up this foundation, or adopt it          | `initialize-project` |                           |
| Write or change any code                     |                      | `code-style`, `anti-slop` |
| Add or extend behavior                       | `implement-feature`  | `architecture`, `testing` |
| Fix a bug                                    | `fix-bug`            | `testing`                 |
| Restructure without behavior change          | `refactor`           | `architecture`            |
| Review a change                              | `review-change`      | those matching the change |
| Improve speed, size, memory or cost          | `optimize`           | `performance`             |
| Add, upgrade or audit dependencies           | `audit-dependencies` | `dependencies`            |
| Handle untrusted input, secrets or user data |                      | `security`                |
| Write or change documents                    |                      | `documentation`           |
| Prepare a release                            | `release-check`      |                           |

## Definition of done

- The requested outcome works and was observed, not assumed.
- Changed behavior has a test that fails without the change, where the project can run tests.
- Every applicable check passes. Failures that existed before are reported as such.
- Documents that the change made wrong are updated.
- The report leads with the result and names what failed, was skipped or was not verified.
