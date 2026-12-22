# Agent-first project foundation

A base of engineering rules and agent skills for starting any project. It assumes no language, framework, package manager or coding agent, and installs nothing.

| Part                                      | Contents                                                  |
| ----------------------------------------- | --------------------------------------------------------- |
| [AGENTS.md](AGENTS.md)                    | Entry point: working rules and routing to everything else |
| `.agents/rules/`                          | Rules by topic, loaded on demand                          |
| `.agents/skills/`                         | Procedures for common tasks, loaded on demand             |
| [decisions](docs/architecture/decisions/) | Why it is built this way                                  |

## Use it

**New project:** create a repository from this template, or copy its files without `.git`. The rules apply at once. When the language and tools are chosen, tell your agent:

> Run the initialize-project skill. This project is <purpose>, built with <stack>.

**Existing project:** commit your own work first. Copy `AGENTS.md`, `CLAUDE.md`, `.agents/` and `.claude/` into it without overwriting files that exist, then give the same instruction. The skill merges with what is there.

The skill can run again after the stack changes. In a new project it replaces this README.

## Change the template

Add a rule only if it holds for every kind of project. Anything specific to a language or product belongs in the project that uses it.
