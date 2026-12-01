# Agent Workflows

## Feature workflow

1. Requirements agent converts the request into acceptance criteria.
2. Backend and frontend engineers implement against the defined scope.
3. Test engineer adds endpoint coverage or identifies build validation.
4. Security reviewer inspects the diff.
5. Release engineer confirms CI readiness.

## Defect workflow

1. Reproduce the defect.
2. Identify the smallest regression test.
3. Fix the root behavior, not the symptom.
4. Run focused tests and the full suite.
5. Record root cause and prevention.

## Pull request workflow

1. Summarize behavior changes and compatibility impact.
2. Link requirements or issue identifiers.
3. List validation commands.
4. List security and deployment considerations.
5. State unresolved risks.
