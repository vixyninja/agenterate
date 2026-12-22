---
name: audit-dependencies
description: Evaluate a package before adding or upgrading it, or audit installed packages for vulnerabilities, disuse and duplication. Use for any dependency change or dependency health check.
---

# Audit dependencies

**Inputs:** the package and the need it serves, or the whole project.

**Rules:** `dependencies`.

## Evaluate one package

1. Describe the need. Look for it in the standard library, existing code and installed packages.
2. Check the registry and repository: exact name, last release, maintainers, license, open advisories.
3. Check version constraints against the project, and list the transitive packages it adds.
4. Recommend adding it, using an alternative, or writing the few lines instead.

## Audit the project

1. Run the ecosystem's vulnerability audit, unused-dependency check and outdated report, where they exist.
2. For each advisory, decide whether the vulnerable code is reachable and whether it ships.
3. Look for packages that serve the same purpose.

Do not upgrade anything during an audit unless asked.

## Verification

- After a change: a clean install from the lockfile, then every project check.

## Done when

- Each package in question has a decision with its reason.
