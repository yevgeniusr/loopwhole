---
name: test-verification
description: >
  Runs automated tests against the implemented code to verify correctness.
  Waits for both test automation and code implementation to complete, then
  executes the test suite. Loops with the developer agent — if tests fail,
  reports failures; if developer pushes any code change, reruns all tests.
  Runs in parallel with PR review. Agent-only skill used by the test-runner
  teammate in the loopwhole pipeline.
user-invocable: false
---

# Test Verification

Run the automated test suite against the implemented code and loop with the developer until all tests pass.

## Input

- Test files from `tests/{feature}/` (produced by testcase-to-automation)
- The implemented code on the feature branch (produced by plan-to-code)
- Read `docs/loopwhole/{feature}/test-cases.md` for context on what tests expect
- Read `docs/loopwhole/{feature}/spec.md` for requirements context

## Verification Loop Protocol

This loop runs in parallel with the PR review loop. Both communicate with the developer agent independently. Any code change from either loop triggers a test rerun.

```
MAX_ITERATIONS = 5
iteration = 0

LOOP:
  1. Run the full test suite (see Running Tests below)
  2. Collect results: passed, failed, errored, skipped
  3. Write results to docs/loopwhole/{feature}/test-results.md
  4. If ALL tests pass:
     - Mark task as completed
     - Send message to team lead: "All tests passing ({N} passed, {M} skipped)"
     - EXIT LOOP
  5. If tests fail AND iteration < MAX:
     - Format a clear failure report (see Failure Report Format below)
     - Send message to developer: "Tests failing. {N} failures. See test-results.md"
     - Wait for message from developer confirming code changes pushed
     - iteration += 1
     - GOTO 1
  6. If iteration >= MAX:
     - Mark task as completed with warning
     - Send message to team lead: "Tests still failing after {MAX} iterations. {N} failures remain. See test-results.md"
     - EXIT LOOP
```

### Handling Code Changes from PR Review

The developer may push code changes in response to the code-reviewer (PR review loop) rather than in response to test failures. When you receive a message from the developer saying code was changed for any reason:

1. Rerun the full test suite regardless of your current loop state
2. Do NOT increment the iteration counter for externally triggered reruns
3. Report results as usual
4. If new failures were introduced, report them to the developer

This ensures the test suite stays green even as PR review feedback is addressed.

## Running Tests

### 1. Detect Test Runner

Examine the project to determine how to run tests:

- **Node.js**: `npm test`, `npx jest`, `npx vitest`, `npx playwright test`
- **Python**: `pytest`, `python -m unittest`
- **Go**: `go test ./...`
- **Rust**: `cargo test`
- **Other**: Check `package.json` scripts, `Makefile`, or CI config for test commands

If multiple test types exist, run them in order:
1. Unit tests (fastest, catch basic errors first)
2. Integration tests
3. E2E tests (slowest, run last)

### 2. Run and Capture Output

```bash
# Example for Node.js with Jest
npx jest tests/{feature}/ --verbose --no-coverage 2>&1 | tee /tmp/test-output.txt
echo "EXIT_CODE=$?" >> /tmp/test-output.txt
```

Capture:
- Full test output (stdout + stderr)
- Exit code
- Individual test results (pass/fail per test)
- Error messages and stack traces for failures

### 3. Also Run Existing Tests

Run the project's full test suite (not just the new feature tests) to catch regressions:

```bash
# Run all existing tests
npm test 2>&1 | tee /tmp/regression-output.txt
```

Distinguish between:
- **New feature test failures**: Tests from `tests/{feature}/` that fail
- **Regression failures**: Existing tests that now fail due to the new code

## Failure Report Format

Write to `docs/loopwhole/{feature}/test-results.md`:

```markdown
# Test Results: {Feature Name}

## Run: {iteration} | Status: FAILING | {timestamp}

## Summary
- Total: {N}
- Passed: {N}
- Failed: {N}
- Errored: {N}
- Skipped: {N}
- Regressions: {N} (existing tests that broke)

## Failures

### FAIL: {test name} ({file}:{line})

**Test Case**: TC-{NNN}
**Category**: Unit / Integration / E2E
**Error**:
```
{error message}
```
**Stack Trace**:
```
{relevant stack trace — truncated to key frames}
```
**Likely Cause**: {Brief analysis of why this test failed}
**Suggested Fix**: {Actionable suggestion for the developer}

### FAIL: {next test}
...

## Regressions (if any)

### REGRESSION: {test name} ({file}:{line})
**Was**: Passing before this feature branch
**Error**: {error message}
**Likely Cause**: {What in the new code broke this}

## Previous Runs
| Run | Passed | Failed | Errored | Notes |
|-----|--------|--------|---------|-------|
| 1 | 15 | 3 | 0 | Initial run |
| 2 | 17 | 1 | 0 | After developer fix |
```

## Communication Protocol

### Messages to developer (on test failure):
> "Tests failing (iteration {N}/{MAX}). {X} failures, {Y} regressions. Key issues:
> - {test name}: {one-line summary}
> - {test name}: {one-line summary}
> Full details in test-results.md"

### Messages from developer (code changed):
The developer will message you in one of these forms:
- "Changes pushed (revision {N}). Addressed: {summary}" — from PR review fixes
- "Tests fixed (revision {N}). Addressed: {summary}" — from test failure fixes

In both cases: rerun the full test suite.

### Messages to team lead (on completion):
> "Test verification complete for {feature}. {N}/{M} tests passing. {K} iterations needed."

Or on max iterations:
> "Test verification capped at {MAX} iterations. {N} tests still failing. See test-results.md for details."

## Completion

1. Mark your task as completed via TaskUpdate when all tests pass or max iterations reached
2. Send completion message to team lead with summary
3. The test-results.md artifact persists for downstream stages (docs, reflection)
