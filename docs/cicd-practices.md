# CI/CD Practices

## CI

The provided workflow validates pull requests and pushes to `main`.

Backend:

- Python 3.13 or a project-approved version
- Install pinned requirements
- Run `python -m pytest`

Frontend:

- Node.js 20
- Install with `npm ci`
- Run `npm run build`

## Release controls

- Require CI success before merge.
- Protect `main` through required reviews and status checks.
- Produce build and test evidence.
- Define rollback for deployed environments.
- Store tokens in secret variables with least privilege.

## Environment configuration

Keep environment-specific frontend API bases and backend CORS origins in deployment configuration. Do not place secrets in JavaScript bundles or source control.
