---
name: release-check
description: Check whether a version is ready to release, covering artifacts, compatibility, configuration and open risks. Use before publishing, tagging or deploying. Does not publish anything.
---

# Check a release

**Inputs:** the version or commit, the target, and the previous release.

**Rules:** `security`, `dependencies`.

## Steps

1. List the changes since the previous release. Mark those that alter public contracts, stored data, configuration or requirements.
2. Confirm that the version number and release notes match those changes, by the project's own convention.
3. Run every check on a clean checkout.
4. Build the artifact the way the release does. Inspect its contents for missing files, secrets and debug output.
5. Install or start the artifact in a clean environment and exercise its main function.
6. Test upgrades and migrations from the previous release, and the way back.
7. Compare required configuration with what the target provides, by name and without reading values.

## Done when

- The report gives a recommendation, the evidence for each step, and unresolved risks.
- Publishing is left to the user, unless they authorized it.
