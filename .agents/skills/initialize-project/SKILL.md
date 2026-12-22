---
name: initialize-project
description: Set up or adopt this agent foundation in a repository by detecting its stack and conventions and specializing the instructions. Use when starting a project from the template, adding the foundation to an existing repository, or refreshing it after the stack changed. Safe to run again.
---

# Initialize a project

**Inputs:** the repository. Use what the user said about purpose and stack; do not invent the rest.

**Limits:** change configuration, instructions and documents only. Leave application code, product content and global settings alone. Do not commit.

## 1. Detect

Look for manifests, lockfiles, build and runtime version files, CI, tests, existing agent instructions and conventions. Run existing checks and record the results as the baseline. Then choose a mode:

| Evidence                                      | Mode                                                                                          |
| --------------------------------------------- | --------------------------------------------------------------------------------------------- |
| No project files, and the user named no stack | **Empty.** Fill in only what is known. Add no language, tool, command or CI                   |
| One project, or the user named a stack        | **Single.** Continue with every step                                                          |
| Several packages or workspaces                | **Monorepo.** Keep shared rules at the root. Add a nested `AGENTS.md` only where rules differ |
| Deliverables are not code                     | **Non-code.** Replace build and test with checks of output, consistency and sources           |

## 2. Specialize

**On a repeated run,** where the Project section is already filled in, use the steps as a checklist: correct only what is wrong. Never duplicate rows, rules or configuration, and keep local customizations.

1. Merge with existing instructions. Existing project rules win; report conflicts.
2. Rewrite the Project section of `AGENTS.md`: purpose, stack, commands, short map and invariants. State an invariant only if code, tests, documents or the user support it, and omit what is unknown. Run each check before listing it. Do not run a command that rewrites existing files; confirm that it exists instead.
3. Use the tools the project already has. In an existing project, propose a missing formatter, linter, type checker or test runner instead of adding it. In a new project, add what the ecosystem treats as standard. Never add a second tool for the same job.
4. Add a technology rule in `.agents/rules/` only for a recurring decision that no tool enforces, with a routing row.
5. Enable every language-aware rule for the comment policy that the linter in use has, including those for TODO markers and commented-out code. Report partial coverage as partial. For other rules that a tool in use can enforce, follow the `documentation` rule on replacing text with checks.
6. Extend `.gitignore` for the stack. Configure CI only when the provider is known and there is a real check to run.
7. Clean up only files that came from the template:
   - Replace the template's `README.md`, titled "Agent-first project foundation", with one for the project. Leave a README that the project already had, and correct only what is wrong.
   - Remove the template's `.github/` files if the project is known to be hosted elsewhere.

## 3. Handle existing violations

Do not reformat or rewrite existing code. Existing comments are not violations. When a new rule reports existing code, record a narrow baseline that still fails on new violations. Do not exclude whole directories.

## Verification

- Every listed check runs, and every link and routing entry resolves. `docs/architecture/decisions/` may be absent until the first record.
- Each new check fails on a temporary bad example, which you then remove.
- Checks that existed before give the same result as the baseline.

## Done when

- The report states the mode, evidence, files changed, tools chosen and why, and each check as passed, failed, skipped, not applicable or not verified.
- Decisions left to the owner are listed, such as license, security contact and branch protection.
