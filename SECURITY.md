# POMP NET MOHAMMAD — Security Policy

## Supported deployment
This repository currently contains the security baseline and CI configuration. These files do not, by themselves, secure a running PasarGuard/Xray server. Runtime protections must be integrated and tested against the actual application, reverse proxy, database, and deployment platform before production use.

## Reporting a vulnerability
Do not publish exploitable details, credentials, tokens, private URLs, or user data in public issues. Contact the repository owner privately through GitHub's private vulnerability reporting feature when enabled.

## Required operational controls
- Keep the panel, Xray, operating system, container images, and dependencies patched.
- Use unique high-entropy administrator credentials and MFA where supported. Remove all sample/default accounts before exposure.
- Store secrets only in the deployment platform's secret manager; never commit .env files, tokens, private keys, database dumps, or subscription tokens.
- Expose only required ports. Restrict the administrative dashboard to a VPN, trusted IP ranges, or an identity-aware access layer where practical.
- Put public HTTP services behind a maintained reverse proxy/WAF with TLS, request-size limits, rate limits, and DDoS protection.
- Enforce server-side authorization on every privileged API action; do not rely on hidden UI controls.
- Use secure, HttpOnly, SameSite cookies; CSRF protection for state-changing browser requests; short-lived sessions; rotation and revocation.
- Back up databases securely and test restoration. Encrypt backups and restrict their access.
- Monitor authentication failures, privilege changes, unexpected processes, outbound connections, and configuration changes.
- Run dependency, secret, and static-code scans on every change.

## Incident response
1. Restrict administrative access and preserve logs.
2. Revoke exposed credentials, API tokens, sessions, and subscription links as appropriate.
3. Identify affected systems and rotate credentials from a trusted device.
4. Patch the root cause, restore from a known-good backup if needed, and verify service integrity.
5. Notify affected users where required.

## Scope and limitations
No control can guarantee that bots or attackers will never gain access, or that a hosting provider will never suspend a service. Compliance with the host's acceptable-use policy and applicable law remains necessary.
