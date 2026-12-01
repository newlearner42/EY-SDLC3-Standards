# Security Guardrails

## Mandatory

- Never commit credentials, API keys, tokens, private keys, or `.env` secrets.
- Use GitHub Actions secrets only for authenticated external services.
- Validate product prices and stock quantities through Pydantic.
- Validate low-stock thresholds in FastAPI.
- Encode user search input before URL construction.
- Keep CORS origins explicit; do not use `*` for credentialed requests.
- Do not log request bodies or personal data unless needed and approved.

## Change review

Review query input, path parameters, CORS, errors, dependencies, and CI configuration.

Security findings require:

- affected file or data flow
- exploit or misuse scenario
- remediation
- residual risk

Style-only observations must not be reported as security findings.
