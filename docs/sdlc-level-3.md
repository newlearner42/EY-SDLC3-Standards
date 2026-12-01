# SDLC Level 3 Process

## Phase gates

### 1. Requirements

- Record actor, business need, scope, constraints, and acceptance criteria.
- Add requirement and edge-case traceability to test cases.
- Confirm whether API or UI behavior changes.

### 2. Design

- Preserve route, model, service, and component boundaries.
- Document API changes, status codes, validation rules, and state transitions.
- Review security and privacy impact before implementation.

### 3. Implementation

- Implement the smallest complete change.
- Use Pydantic validation and explicit HTTP errors.
- Keep React data fetching outside presentational components through `api.js`.

### 4. Testing

- Add endpoint tests for HTTP status and JSON payload.
- Cover success, not-found, search, low-stock, and inactive-product behavior.
- Run backend tests and the frontend build.

### 5. Security

- Reject secrets in source and logs.
- Review CORS, inputs, URLs, dependencies, and error exposure.
- Require explicit authorization design if protected functionality is introduced.

### 6. Release

- Require passing CI.
- Verify API and frontend origins.
- Record release notes and rollback conditions.

### 7. Operation

- Monitor availability and failures through the platform chosen for deployment.
- Record incidents, validate fixes, and add regression coverage.
