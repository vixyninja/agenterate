# Security and privacy

**Scope:** trust boundaries, secrets, user data and automation.

## Required

- Validate untrusted input where it enters: type, size, range and format.
- Encode or parameterize output for its destination: SQL, shell, markup, paths, URLs.
- Give each process, token and pipeline the least privilege it needs.
- Load secrets from the environment or a secret store. Document names, never values.
- Collect, store and transmit only the data the feature needs.
- Limit size, time and retries for work an outsider can trigger.
- Use maintained libraries for cryptography, authentication and parsing hostile formats.

## Prohibited

- Secrets in code, history, logs, examples or command output.
- Executing or evaluating strings built from input.
- Production credentials or personal data in development and tests.
- Disabling a security check without a recorded reason.
- Running untrusted code in a pipeline that holds secrets or write access.
- Treating ignore files as access control.

## Verification

- Run the project's security checks. For each changed boundary, try one hostile input.
