---
name: coding-standards
description: Apply FastAPI and React coding standards for implementation, review, and refactoring.
---

# Coding standards

1. Read the relevant implementation and test files.
2. Preserve existing package boundaries and HTTP contracts.
3. Keep FastAPI routes thin and Pydantic models in the model module.
4. Keep catalogue behavior in `product_service.py`.
5. Keep API transport behavior in `frontend/src/api.js`.
6. Preserve active filtering, search semantics, validation constraints, and HTTP behavior.
7. Add focused tests and run the narrowest relevant validation.
8. Update only directly related documentation.
