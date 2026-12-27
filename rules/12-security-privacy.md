# Application Security and Privacy Rules

Security controls must be enforced at trust boundaries. Frontend hiding, client-side validation, and obscured URLs are not security controls.

## Identity and access

- Use a mature authentication library or identity provider. Do not implement custom password hashing, token signing, OAuth, or cryptographic protocols.
- Hash passwords with a modern password hashing algorithm such as Argon2id or bcrypt using maintained libraries and appropriate parameters.
- Store sessions and tokens securely. For cookie-based browser sessions, use Secure, HttpOnly, and an appropriate SameSite policy; evaluate CSRF protections for the chosen architecture.
- Enforce authorization on the server for every action and every resource.
- Check ownership and tenant membership on every read, update, delete, export, and download.
- Never rely on a hidden button, route guard, or user-supplied role field to enforce access.
- Prevent mass assignment: allow-list fields users may update; never trust fields such as isAdmin, ownerId, price, tenantId, or role from an untrusted client.
- Use least privilege for users, service accounts, database roles, API tokens, and CI credentials.
- Require stronger verification for high-risk account, billing, and security changes.
- Provide secure session revocation and account recovery.

## Secrets and credentials

- Never place private API keys, service-role database keys, signing secrets, or database credentials in frontend code, public repositories, logs, screenshots, or client-visible environment variables.
- Keep secrets in a server-side secret manager or protected deployment environment.
- Public/anonymous client keys are not a substitute for authorization; configure database policies and backend checks.
- Rotate credentials that were exposed or committed. Removing a secret from the latest commit does not make the leaked credential safe.
- Scan repository history and CI output for secrets.
- Use separate credentials for local, staging, and production environments.
- Scope and rotate tokens; avoid long-lived broad permissions.

## Input, query, and output safety

- Validate all untrusted input server-side: type, length, format, range, allowed values, ownership, and business constraints.
- Use parameterized queries or safe ORM query builders. Never concatenate untrusted values into SQL.
- Encode output for its rendering context. Use safe templating defaults and sanitize rich HTML with a maintained allow-list sanitizer when rich content is required.
- Avoid unsafe HTML injection APIs unless the content is trusted and sanitized.
- Validate file uploads by content, size, extension policy, MIME type, and storage location. Do not trust the browser's file type.
- Store uploads outside executable web roots or in isolated object storage; scan or transform files when risk warrants it.
- Restrict outbound network access from servers that process user-provided URLs to reduce SSRF risk.
- Avoid leaking internal IDs, sensitive fields, password hashes, tokens, or unnecessary personal data in API responses.

## Browser and transport security

- Enforce HTTPS and secure transport for production.
- Configure CORS with explicit trusted origins. CORS is not authentication and does not prevent server-to-server abuse.
- Add appropriate security headers, including Content-Security-Policy, HSTS, frame protections, and content-type protections based on deployment needs.
- Configure CSP deliberately; do not solve policy failures by allowing all sources.
- Use CSRF protection for cookie-authenticated state-changing requests when applicable.
- Set cookies with appropriate domain, path, expiry, Secure, HttpOnly, and SameSite attributes.
- Avoid putting credentials or personal data in URLs, where they may leak through history and referrers.

## Abuse prevention and rate limiting

- Rate-limit login, OTP, password reset, signup, search, expensive APIs, and other abuse-prone endpoints.
- Use multiple signals as appropriate (account, IP, device/risk context) while avoiding unfair lockout of shared networks.
- Return appropriate 429 responses and safe retry guidance.
- Use bot protection proportionate to risk; CAPTCHA or managed challenges should have accessible alternatives.
- Monitor credential stuffing, brute-force patterns, and anomalous usage.

## Data privacy

- Collect the minimum data required for a stated purpose.
- Define purpose, retention, access, deletion, and export behavior for personal data.
- Encrypt sensitive data in transit and at rest using platform-managed or established cryptographic services.
- Do not invent custom encryption. Separate encryption keys from encrypted data and define key rotation.
- Mask or redact personal and secret data in logs.
- Restrict access to production data and audit privileged access.
- Avoid using real customer data in development or tests unless explicitly approved and protected.
- Respect consent and user preferences for analytics, tracking, and marketing.
- Ensure deletion workflows include derived stores and applicable backups according to documented retention policy.

## Resilience and supply chain

- Keep dependencies updated and scan for known vulnerabilities.
- Pin or lock dependency versions using the project's package manager.
- Review package provenance, permissions, maintenance, and transitive dependencies before adding a dependency.
- Avoid running untrusted install scripts or copied shell commands without inspection.
- Use static analysis, dependency scanning, secret scanning, and container/image scanning where applicable.
- Protect CI/CD credentials and require least-privilege workflow permissions.

## High-risk change gate

Before changing authentication, authorization, payment, tenancy, secrets, personal data, file uploads, or security policies:
1. Identify trust boundaries and threat scenarios.
2. Review the permission model and affected resources.
3. Add tests for unauthorized and cross-tenant access.
4. Review logging and data exposure.
5. Obtain human review for production-impacting changes.
6. Document the security decision and residual risks.

Never weaken a security control simply to make a test or demo pass.
