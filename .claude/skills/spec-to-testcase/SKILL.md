---
name: spec-to-testcase
description: >
  Accepts a specification and generates a comprehensive test case suite
  covering happy paths, edge cases, error states, and non-functional
  requirements. Agent-only skill used by the qa-engineer teammate in the
  loopwhole pipeline.
user-invocable: false
---

# Spec to Test Cases

Generate a complete test case suite from a business specification.

## Input

Read `docs/loopwhole/{feature}/spec.md`. The feature path is provided in your task description.

## Process

### 1. Analyze the Spec

- Read all functional requirements (FR-XXX)
- Read all non-functional requirements (NFR-XXX)
- Read all edge cases and error states
- Read acceptance criteria

### 2. Design Test Cases

For each functional requirement, generate one or more test cases:

- **Happy path**: The requirement works as specified under normal conditions
- **Negative path**: Invalid input, missing data, unauthorized access
- **Boundary values**: Min/max, empty, null, very large inputs
- **Error recovery**: System handles failures gracefully

Follow the template in [references/testcase-template.md](references/testcase-template.md).

#### Test Case Structure

Each test case must have:
- **ID**: TC-{NNN} (sequential)
- **Category**: Unit / Integration / E2E / Performance / Security
- **Priority**: P0 (critical path) / P1 (important) / P2 (nice to have) / P3 (edge case)
- **Linked Requirements**: Which FR-XXX or NFR-XXX this tests
- **Preconditions**: Required state before the test
- **Steps**: Numbered actions with expected results for each step
- **Postconditions**: Expected system state after the test

### 3. Ensure Coverage

Build a coverage matrix mapping every requirement to its test cases:

| Requirement | Test Cases | Coverage |
|-------------|-----------|----------|
| FR-001 | TC-001, TC-002, TC-003 | Full |

Every FR and NFR must have at least one test case. Flag any gaps.

### 4. Categorize Tests

Group test cases by type for the automation phase:

- **Unit tests**: Isolated function/method tests, no external dependencies
- **Integration tests**: Tests that cross module/service boundaries
- **E2E tests**: Full user flow tests through the entire system
- **Performance tests**: Load, stress, response time benchmarks
- **Security tests**: Input validation, auth checks, injection prevention

### 5. Quality Checks

- [ ] Every functional requirement has at least one test case
- [ ] Every non-functional requirement has at least one test case
- [ ] Every edge case from the spec has a corresponding test case
- [ ] Every test step has an explicit expected result
- [ ] Test data requirements are specified
- [ ] No duplicate test cases

## Output

Write to `docs/loopwhole/{feature}/test-cases.md`.

## Completion

1. Mark your task as completed via TaskUpdate
2. Send message to team lead: "Test cases complete for {feature}. {N} test cases ({unit}/{integration}/{e2e}/{perf}/{sec}). Full coverage matrix included."
