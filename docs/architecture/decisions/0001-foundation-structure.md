# 0001: Foundation structure

Status: accepted, 2026-12-22

## Context

One foundation has to serve projects in any language, and work that is not software. Rules for one stack are noise in another, and every loaded instruction costs agent context.

## Decision

Two layers, both plain files:

1. **Universal core.** The working rules in `AGENTS.md`, `.agents/rules/` and `.agents/skills/`. It names no language, framework or package manager.
2. **Project context.** The Project section of `AGENTS.md`. The `initialize-project` skill fills it in from evidence in the repository.

The foundation ships no tooling, executable check or technology-specific rule. The language is unknown when a project starts, and any of these would impose a runtime or a product type on it. A project adds its own when its stack is known.

`AGENTS.md` is canonical. Agents find the rest as follows:

- `CLAUDE.md` only imports `AGENTS.md`, for Claude Code sessions that cannot read it directly.
- According to their documentation, Codex, OpenCode and GitHub Copilot read `.agents/skills`. Claude Code reads `.claude/skills`, which is a symlink to it.
- No tool loads `.agents/rules/` by itself. The routing table in `AGENTS.md` leads to the rules, and also serves agents that support neither path.

## Consequences

- Until a project has tooling, the rules depend on the agent and the reviewer.
- Git on Windows needs `core.symlinks=true`, or a copy of the skills in `.claude/skills`.
- Projects do not receive later template changes automatically. Copy the core files again and review the diff.
