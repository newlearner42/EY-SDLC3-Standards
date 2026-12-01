# Coding Standards

## Python and FastAPI

- Target Python 3.11 or newer.
- Import application modules from `app`, for example `from app.models import Product`.
- Keep route definitions in `main.py`.
- Keep Pydantic schemas in `models.py`.
- Keep catalogue behavior in `product_service.py`.
- Use `HTTPException` for missing product resources.
- Preserve ID, price, and stock constraints.
- Keep search trimming and case-insensitive matching.

## React

- Use function components and hooks.
- Use ES modules.
- Keep mount code in `main.jsx`.
- Keep API transport in `api.js`.
- Keep UI state and rendering in `App.jsx`.
- Preserve loading, error, and no-result states.
- Keep search input labels and tables accessible.

## General review

- Make surgical changes.
- Avoid database or authentication migrations unless approved.
- Do not commit generated output or caches.
- Update directly related tests and documentation.
