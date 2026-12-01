# EY SDLC Level 3 Standards

Reusable GitHub Copilot standards for the Reliance Digital Store Operations project. This repository defines a complete, architecture-aware software development lifecycle for a FastAPI and React application.

## Framework

- [.github/copilot-instructions.md](.github/copilot-instructions.md): repository-wide default instructions
- [.github/agents/](.github/agents): specialised Copilot agents
- [.github/skills/](.github/skills): task-specific reusable skills
- [.github/workflows/ci.yml](.github/workflows/ci.yml): backend and frontend CI
- [docs/](docs): lifecycle, coding, testing, security, and delivery guidance
- [templates/](templates): issue, pull request, threat, and release templates

## Lifecycle coverage

| Phase | Primary guidance |
| --- | --- |
| Requirements | [Lifecycle workflows](docs/agent-workflows.md) |
| Design | [Architecture and coding standards](docs/coding-standards.md) |
| Implementation | [Copilot instructions](.github/copilot-instructions.md) |
| Testing | [Testing guidelines](docs/testing-guidelines.md) |
| Security | [Security guardrails](docs/security-guardrails.md) |
| Build and release | [CI/CD practices](docs/cicd-practices.md) |
| Operations | [SDLC Level 3 process](docs/sdlc-level-3.md) |

## Project architecture

The framework is tailored to this application:

- Backend: Python 3.11+, FastAPI, Pydantic
- Frontend: React 18 and Vite
- Backend data: module-level in-memory `_PRODUCTS`
- API: `/health` and `/api/products*`
- Backend tests: pytest and `FastAPI.testclient.TestClient`
- Frontend validation: `npm run build`

Do not introduce a database, authentication system, deployment platform, or new frontend framework unless an approved change specification requires it.

## Apply this framework

Copy or link the `.github` directory into a target repository. Update environment-specific values in CI and deployment documentation, but preserve the separation between route adapters, Pydantic models, catalogue services, React components, and API helpers.

## Validation

```powershell
cd reliance-digital-store-portal\backend
pytest

cd ..\frontend
npm install
npm run build
```
