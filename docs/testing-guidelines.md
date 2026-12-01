# Testing Guidelines

## Backend

Add integration tests in `backend/tests/test_products.py` using `TestClient`.

Test:

- Health check.
- Active product listing.
- Trimmed, case-insensitive search.
- Unknown product ID.
- Low-stock threshold.
- Validation of negative stock or non-positive price when those models are exercised.

Commands:

```powershell
cd reliance-digital-store-portal\backend
pytest tests/test_products.py
pytest tests/test_products.py::test_search_products
pytest
```

## Frontend

There is no configured frontend test runner or lint script. Use `npm run build` for build validation. Browser tests may be added only with an explicit test dependency and scripts.

## Coverage rule

Every behavior change should have a regression assertion or build-time boundary it was not possible to test, reported explicitly.
