# POMP NET MOHAMMAD — Repository Security Baseline

This repository-level baseline is not a substitute for application and server hardening.

## Automated checks configured here
- CodeQL static analysis for Python and JavaScript.
- Dependabot update proposals for Python, npm, Docker, and GitHub Actions.
- Ignore rules for common local secrets, private keys, databases, logs, and build artifacts.

## Required before production
- Review CodeQL and dependency alerts; do not treat a green workflow as proof of security.
- Enable Secret scanning and Push protection in GitHub Settings → Security.
- Enable private vulnerability reporting.
- Require MFA for all GitHub accounts with write/admin access.
- Protect `main`: require pull requests and passing checks; restrict direct pushes.
- Pin third-party GitHub Actions to reviewed full commit SHAs before relying on them for sensitive deployments.
- Configure least-privilege deployment credentials and separate staging/production secrets.
- Keep the admin interface private or IP/identity restricted where possible.
- Configure reverse-proxy rate limiting, TLS, secure headers, request-size limits, and logging.
- Verify authentication, authorization, CSRF, session revocation, backup/restore, and firewall rules against the actual deployed application.

## Important
The repository was empty when this baseline was added. No application source, deployment configuration, server, database, or live endpoint was available to audit or modify. Do not deploy this baseline as if it were a secured panel. Import the actual project source and perform a runtime integration review first.
