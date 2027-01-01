# Testing, Security, and Deployment Playbook

## Testing strategy

Use the level of testing appropriate to the project:
- Unit tests for isolated logic.
- Integration tests for connected components.
- End-to-end tests for important user journeys.
- Manual checks for visual, usability, and device-specific behavior.
- Performance tests for meaningful workloads.

A test that was written but not executed is not a passing test.

## Debugging

When reporting a defect, include:
- Expected behavior.
- Actual behavior.
- Reproduction steps.
- Relevant logs or error messages.
- Environment and version details.
- Whether the issue is reproducible.

Fix the root cause where possible, then rerun the relevant tests.

## Security baseline

- Never commit credentials, private keys, tokens, or passwords.
- Use environment variables or a secret manager.
- Validate and normalize untrusted input.
- Enforce authorization on the server.
- Use HTTPS for network traffic.
- Keep dependencies updated and review their sources.
- Avoid logging secrets or sensitive personal data.
- Request only the permissions the application needs.
- Back up important data before migrations or destructive actions.

## Deployment

Before deployment:
1. Confirm the target environment.
2. Check build and runtime configuration.
3. Confirm secrets are configured outside source code.
4. Run available tests and production build.
5. Review database migrations and backups.
6. Check domains, HTTPS, and access controls.
7. Define rollback or recovery steps.
8. Obtain approval before public or production changes.

After deployment, verify the actual deployed URL or service health. A successful build does not by itself prove the application works in production.

## Honest reporting

Report:
- Commands actually run.
- Tests actually executed.
- Results and failures.
- Deployment target and confirmation, if deployed.
- Checks that remain incomplete.

Never fabricate test output or deployment success.
