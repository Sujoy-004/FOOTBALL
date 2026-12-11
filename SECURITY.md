# Security Policy

## Reporting Security Issues

We take the security and integrity of the FOOTBALL platform seriously.

If you believe you have discovered a security vulnerability in this project, please report it privately through GitHub Private Vulnerability Reporting:

1. Navigate to the repository's **Security** tab.
2. Select **Advisories** from the sidebar.
3. Click **Report a vulnerability** to open a confidential advisory draft.

Alternatively, you may contact the repository owner directly through GitHub.

Please do not disclose potential security vulnerabilities in public issues, discussions, or pull requests until they have been addressed.

## Scope & Verification

- This project processes external sports data and produces deterministic and Monte Carlo simulation outputs.
- API keys, credentials, and environment secrets must never appear in repository source code, tests, or build logs.

## Controls in place (verified in `web/security.py`)

- Operator sync and production refresh require `ADMIN_KEY` via the `X-Admin-Key` header (or `admin_key` query parameter), compared in constant time (`hmac.compare_digest`); production refuses when the key is unset or mismatched (HTTP 403).
- CORS is restricted to configured `ALLOWED_ORIGINS` plus localhost defaults and Cloudflare Pages/Workers origins.
- Log records, tracebacks, and error payloads are passed through secret redaction; unhandled exceptions return a generic error without tracebacks in production.

These controls are documented as implemented — they are not a security certification and not a claim that the system is free of vulnerabilities.
