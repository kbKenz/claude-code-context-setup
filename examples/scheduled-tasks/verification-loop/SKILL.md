---
name: verification-loop
description: Hourly build verification — lint, tests, types
---

<!-- Customize: replace commands with project-specific lint/test/type-check commands. -->

Run the verification loop on the project.

## Phase 1: Code Quality
1. Run [LINT_FORMAT_CHECK_COMMAND] — report formatting issues
2. Run [LINT_CHECK_COMMAND] — report lint violations

## Phase 2: Tests
3. Run [TEST_COMMAND] — run tests, stop on first failure

## Phase 3: Type Checking
4. Run [TYPE_CHECK_COMMAND] — check types, show last 20 lines

## Output

For each phase: report PASS or FAIL with a brief summary.
If any step fails, show the specific errors.
Do NOT attempt to fix anything — just report.
