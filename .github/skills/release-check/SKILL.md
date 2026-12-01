---
name: release-check
description: Validate release readiness from tests, build, configuration, and deployment evidence.
---

# Release check

1. Confirm backend tests pass.
2. Confirm frontend build succeeds.
3. Check CORS and API base URL configuration.
4. Confirm no secrets or environment credentials are committed.
5. Verify CI artifact and release evidence.
6. Produce a go/no-go summary with known risks.
