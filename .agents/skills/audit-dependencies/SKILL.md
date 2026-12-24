---
name: audit-dependencies
description: Evaluate a package before adding or upgrading it, or audit installed packages for vulnerabilities, disuse and duplication. Use for any dependency change or dependency health check.
---

# Audit dependencies

**Inputs:** the package and the need it serves, or the whole project.

## Evaluate one package

1. Describe the need. Look for it in the standard library, existing code and installed packages.
2. Check the registry and repository: exact name, source, last release, maintainers, license, open advisories.
3. Check that it supports the versions and platforms the project targets. List its cost in size, build time, run time and transitive packages, and how hard it is to replace.
4. Recommend adding it, using an alternative, or writing the few lines instead.

## Add or upgrade

- Use the project's package manager and version policy. Never add a second package manager or lockfile.
- Keep the lockfile in version control where the ecosystem expects one.
- Separate development from runtime dependencies.
- Read the changelog before a major upgrade, and upgrade it separately. Make no bulk or forced upgrades.

## Audit the project

1. Run the ecosystem's vulnerability audit, unused-dependency check and outdated report, where they exist.
2. For each advisory, decide whether the vulnerable code is reachable and whether it ships.
3. Look for packages that serve the same purpose.

Do not upgrade anything during an audit unless asked.

## Done when

- Each package in question has a decision with its reason.
- After a change, a clean install from the lockfile works.
