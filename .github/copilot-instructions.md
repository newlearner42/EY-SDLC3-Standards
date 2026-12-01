# Reliance Digital Copilot Instructions

## Architecture

- `backend/app/main.py` defines FastAPI routes and CORS configuration.
- `backend/app/models.py` defines Pydantic API models.
- `backend/app/services/product_service.py` owns catalogue data and query behavior.
- `backend/tests/test_products.py` contains `TestClient` integration tests.
- `frontend/src/main.jsx` mounts React.
- `frontend/src/App.jsx` owns catalogue UI and search state.
- `frontend/src/api.js` owns API URL, fetch calls, encoding, and HTTP error handling.

## Implementation boundaries

- Keep thin route adapters in `main.py`.
- Keep reusable catalogue behavior in `product_service.py`.
- Keep API schemas in `models.py`.
- Keep frontend API integration in `api.js`.
- Preserve `/health` and `/api/products*`.
- Preserve integer product IDs, positive prices, and non-negative stock quantities.
- Preserve active-product filtering and case-insensitive trimmed name search.
- Preserve the low-stock default threshold of `5` and minimum threshold of `0`.
- Do not claim database-backed behavior; `_PRODUCTS` is in memory.

## SDLC workflow

For every task:

1. Inspect requirements and existing behavior.
2. Identify the smallest affected implementation and test surface.
3. Create or update tests before or alongside behavior changes.
4. Implement only the requested scope.
5. Run the narrowest relevant test or build.
6. Run the complete backend suite for backend changes.
7. Run `npm run build` for frontend or API integration changes.
8. Report changed files, validation, remaining risks, and unavailable checks.

## Change review

- Review data validation, active-product filtering, search edge cases, HTTP status codes, CORS impact, loading state, and API error state.
- Reject unrelated refactoring, dependency upgrades, or architectural migrations unless requested.
- Never expose secrets or introduce insecure fallback behavior.
