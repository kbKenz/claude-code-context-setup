---
paths:
  - "[test-file-patterns]"
last_updated: "[today]"
---

# Testing Conventions

<!-- Customize based on detected test framework, markers, and patterns. -->

## Framework
- [Detected test framework] with [coverage tool if any]
- Config: [config file location]

## Running Tests
```bash
# [Main test command]              # Run all tests
# [Single test command]            # Run specific test
# [Skip slow/integration command]  # Fast iteration
```

## Test Structure
- Tests live in [detected locations]
- Naming: `test_[thing]_[scenario]_[expected]`
- One assertion per test when practical

## Markers / Tags
- [Detected markers and their meaning]

## Mock Patterns
- Mock at usage site, not definition site
- External services always mocked in unit tests
- Mock return values must match actual API shapes

## Test Data
- No real PII in test fixtures — use obviously fake data
- Clean up test data in teardown
- Use factories/fixtures for common objects

## Common Mistakes
- Missing async markers on async tests (causes silent pass)
- Mocking everything then asserting the mock was called (vacuous test)
- Tests that only check "no exception thrown" (weak assertion)
