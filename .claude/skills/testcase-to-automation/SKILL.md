---
name: testcase-to-automation
description: >
  Accepts a test case suite and generates automated test files including
  unit tests, integration tests, and e2e tests. Detects the project's test
  framework and follows existing conventions. Agent-only skill used by the
  qa-engineer teammate in the loopwhole pipeline.
user-invocable: false
---

# Test Case to Automation

Generate automated test code from a test case suite document.

## Input

- Read `docs/loopwhole/{feature}/test-cases.md` for the test cases
- Read `docs/loopwhole/{feature}/spec.md` for additional context

## Process

### 1. Detect Test Stack

Analyze the existing project to determine:

- **Test framework**: Jest, Vitest, Playwright, Cypress, pytest, Go testing, etc.
- **Assertion library**: Built-in, Chai, expect, etc.
- **Test runner**: How tests are executed (npm test, pytest, go test, etc.)
- **Existing patterns**: File naming, directory structure, setup/teardown patterns
- **Mocking approach**: Jest mocks, MSW, test doubles, etc.
- **Fixtures**: How test data is managed

If no test framework exists, choose one appropriate for the project's language/stack and document the choice.

### 2. Map Test Cases to Files

Group test cases by module and type:

```
tests/{feature}/
├── {module}.unit.test.{ext}
├── {module}.integration.test.{ext}
└── {module}.e2e.test.{ext}
```

Use the project's existing naming conventions if they differ from the above.

### 3. Generate Test Code

For each test case:

1. Create a test function matching the test case ID and title
2. Implement preconditions as setup/beforeEach
3. Translate each test step into assertions
4. Implement postconditions as teardown/afterEach
5. Add appropriate mocks for external dependencies

Follow these principles:
- Tests should be self-contained and independent
- Use descriptive test names that explain what is being tested
- Group related tests using describe/context blocks
- Include setup fixtures and test data inline or in fixtures files
- Add comments linking back to test case IDs (e.g., `// TC-001`)

### 4. Handle Missing Implementation

Since the feature code may not exist yet:

- Write tests that will fail with clear error messages when the implementation is missing
- Use proper imports that match the planned file structure from the implementation plan
- Mark tests that cannot be written without the implementation as `.todo` or `.skip` with a comment explaining what is needed

### 5. Verify Test Code

- Run the test suite to check for syntax errors and import issues
- Fix any errors that are due to test code bugs (not missing implementation)
- Note which tests are expected to fail due to missing implementation

## Output

Write test files to `tests/{feature}/` directory using appropriate naming conventions.

## Completion

1. Mark your task as completed via TaskUpdate
2. Send message to team lead: "Test automation complete for {feature}. {N} test files generated ({unit}/{integration}/{e2e}). {M} tests will pass once implementation exists."
