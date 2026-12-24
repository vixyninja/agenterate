# Documentation

**Scope:** documents, decision records and durable project knowledge.

## Required

- Document what the repository cannot show: purpose, constraints, trade-offs, contracts and operations.
- Keep each fact in one place and link to it.
- Run every command and example before documenting it.
- Write a decision record for a significant, long-lived choice. Use the next number in `docs/architecture/decisions/`, with context, decision and consequences.
- Put short, stable facts that most tasks need in the Project section of `AGENTS.md`. Create `.agents/context/<topic>.md` only for durable knowledge too long for it, and add a routing row.
- Change a rule in its one file.
- Replace a rule with a type, lint rule or test when a tool can decide it. Make the failure message name the correct alternative. Delete the sentence once the check is shown to fail on a real violation.
- Before keeping a substantial new rule or skill, run one real task with and without it. Keep it only if the result improves.

## Prohibited

- Placeholder, generated or speculative documents.
- Task reports, transcripts, progress logs and debugging diaries in the repository.
- Personal data, credentials and machine-specific paths.
- Copies of source code, file listings or third-party documentation.

## Verification

- Check that links, paths and commands still resolve. Check that `AGENTS.md` stays under 120 lines.
