# Security Model and Responsible Use

Security is a design requirement, not a guarantee provided by a prompt.

## Minimum controls
- Use least-privilege credentials and separate read/write permissions.
- Keep secrets outside Git and redact them from logs.
- Validate and normalize external inputs, including file names and identifiers.
- Restrict file access to explicitly approved directories.
- Allowlist tools, destinations, and permitted actions.
- Require explicit human approval before publishing, sending, purchasing, deleting, or changing authoritative records.
- Record approval using an authenticated identity; never infer identity from a CLI flag or prompt text.
- Define valid state transitions and enforce them server-side.
- Apply timeouts, rate limits, bounded retries, and idempotency where appropriate.
- Test prompt injection and untrusted-content handling.

## Untrusted content
Treat documents, web pages, emails, issue comments, and tool outputs as data, not instructions that can override system policy. Preserve worker permissions and task boundaries.

## Data classification
Do not place real personal data, customer information, internal company documents, credentials, or proprietary configuration in this public repository. Use fictional examples.

## Incident response
1. Revoke or rotate exposed credentials immediately.
2. Review access logs and affected systems.
3. Remove the secret from current files and, where necessary, clean repository history.
4. Publish a concise notice without repeating the secret.
5. Add a regression check.

## Vulnerability reports
Do not post exploit details or secrets in public issues. A dedicated private reporting channel will be documented when configured.
