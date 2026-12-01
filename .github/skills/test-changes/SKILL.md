---
name: test-changes
description: Select and run relevant backend tests and frontend builds for a code change.
---

# Test changes

1. Map changed code to the test or build that covers it.
2. Run `pytest tests/test_products.py::<test_name>` for a single endpoint test.
3. Run `pytest tests/test_products.py` for endpoint coverage.
4. Run `pytest` for the complete backend suite.
5. Run `npm run build` for React, Vite, or API integration changes.
6. Report passed and unavailable checks explicitly.
