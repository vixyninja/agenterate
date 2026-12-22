# Dependencies

**Scope:** adding, upgrading and removing third-party code.

## Required

Before adding one, answer:

1. Why the standard library, existing code and installed packages are not enough.
2. What it costs at run time, at build time, in size and in transitive packages.
3. Whether it is maintained, free of open advisories and compatibly licensed.
4. Whether it supports every platform the project targets.
5. How hard it is to replace.

- Use the project's existing package manager and version policy. Commit the lockfile where the ecosystem expects one.
- Separate development from runtime dependencies.
- Confirm the exact package name and its source before installing.
- Read the changelog before a major upgrade, and upgrade it separately.

## Prohibited

- Packages for trivial operations, or a second one for a purpose already served.
- Unused packages.
- A second package manager or lockfile.
- Bulk, forced or silent upgrades.

## Verification

- Do a clean install from the lockfile, then run the project's checks and vulnerability audit.
