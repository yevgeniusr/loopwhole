---
name: plan-to-code
description: >
  Accepts a finalized implementation plan and generates production code.
  Creates a feature branch, makes atomic commits per step, and opens a PR.
  Handles revision requests from the code-reviewer and the test-runner.
  Notifies both after every code change. Agent-only skill used by the
  developer teammate in the loopwhole pipeline.
user-invocable: false
---

# Plan to Code

Implement a feature based on an approved implementation plan.

## Input

- Read `docs/loopwhole/{feature}/plan.md` (must be approved)
- Read `docs/loopwhole/{feature}/spec.md` for requirements context
- Read `docs/loopwhole/{feature}/test-cases.md` for expected behavior (if available)

## Process

### 1. Branch Setup

```bash
git checkout -b feat/loopwhole-{feature-slug}
```

### 2. Implement Step by Step

Follow the plan's implementation steps in order. For each step:

1. **Read** the target file (if modifying an existing file)
2. **Make the change** as described in the plan
3. **Verify** the change:
   - File parses/compiles without errors
   - Linting passes (if linter is configured)
   - Type checking passes (if applicable)
4. **Commit** with a descriptive message:
   ```
   feat({feature}): {step description}

   Implements step {N} of the implementation plan.
   - {brief change summary}
   ```

### 3. Implementation Guidelines

- Follow existing codebase conventions (naming, formatting, patterns)
- Reuse existing utilities and helpers identified in the plan
- Add inline comments only for non-obvious logic
- Do not add features beyond what the plan specifies
- Handle errors at integration points (external APIs, database, file I/O)
- Do not introduce security vulnerabilities (validate inputs, sanitize outputs)

### 4. Run Verification

After all steps are implemented:

1. Run the project's linter (if configured)
2. Run the project's type checker (if configured)
3. Run existing test suite to check for regressions
4. Run the new tests from `tests/{feature}/` (if they exist)
5. Fix any issues found

### 5. Create the PR

```bash
git push -u origin feat/loopwhole-{feature-slug}
gh pr create --title "{feature title}" --body "$(cat <<'EOF'
## Summary
- Implements {feature} per approved plan
- See docs/loopwhole/{feature}/spec.md for requirements
- See docs/loopwhole/{feature}/plan.md for implementation details

## Changes
{List of key changes}

## Test Plan
- [ ] Existing tests pass (no regressions)
- [ ] New tests pass
- [ ] Manual verification of key flows
EOF
)"
```

### 6. Record PR Info

After creating the PR, send a message to the team lead with the PR URL.

## Handling Revisions

You will receive revision requests from two sources that run in parallel:
- **code-reviewer** — PR review feedback (code quality, spec compliance)
- **test-runner** — Test failure reports (failing tests, regressions)

### On message from code-reviewer:

1. Read `docs/loopwhole/{feature}/pr-review.md` for review feedback
2. Also check PR comments via `gh pr view {pr-number} --comments`
3. Address each issue:
   - Fix the code
   - Commit with a descriptive message: `fix({feature}): {what was fixed}`
   - Push to the same branch
4. Send message to code-reviewer: "Changes pushed (revision {N}). Addressed: {summary}"
5. Send message to test-runner: "Changes pushed (revision {N}). Addressed: {summary}" — so tests rerun

### On message from test-runner:

1. Read `docs/loopwhole/{feature}/test-results.md` for the failure report
2. For each failing test:
   - Read the test file to understand what it expects
   - Read the suggested fix from the failure report
   - Fix the implementation code
3. Commit with: `fix({feature}): fix failing tests — {summary}`
4. Push to the same branch
5. Send message to test-runner: "Tests fixed (revision {N}). Addressed: {summary}"
6. Send message to code-reviewer: "Changes pushed (revision {N}). Addressed: {summary}" — so PR review reruns

**Important**: Always notify BOTH the test-runner and code-reviewer after every push, regardless of which one triggered the change. This ensures test verification reruns after PR review fixes and vice versa.

## Completion

1. Mark your task (T6) as completed after creating the initial PR
2. Send message to team lead: "PR #{number} created for {feature}. {N} commits, {M} files changed."
3. Remain active for revision requests during both PR review (T8) and test verification (T7)
