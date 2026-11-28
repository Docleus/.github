# Security

## Supported versions

Docleus publishes `0.0.x` preview releases. No stable release or
security-maintenance window is promised yet. Use the latest patched preview
and review its release notes before upgrading.
Do not treat a development checkout as a hardened deployment.

## Reporting a vulnerability

Do not post exploit details, credentials, or private data in a public issue.
Use the repository's **Security > Report a vulnerability** flow when available.
If private reporting is not enabled, ask a maintainer for a private contact
channel without disclosing the vulnerability. Maintainers must keep private
reporting available and test that channel before publishing a release.

Include the affected source revision or image digest, deployment configuration
with secrets removed, reproduction steps, and the expected security boundary.

## Deployment boundaries

Plugins run in-process with full instance privileges. Install only plugins you
trust. `--dev` grants administrator access to anyone who signs in and must not be
used on a public instance. Use TLS, restrict trusted forwarding headers to your
reverse proxy, and back up the database, blob store, and deployment configuration.
