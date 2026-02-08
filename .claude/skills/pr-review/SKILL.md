---
name: pr-review
description: >
  Reviews a pull request for correctness, security, spec compliance, and code
  quality. Loops with the developer agent until the PR meets standards (max 3
  iterations). Agent-only skill used by the code-reviewer teammate in the
  loopwhole pipeline.
user-invocable: false
---

# PR Review

Review a pull request and loop with the developer until it meets quality standards.

## Input

- Read the PR diff: `gh pr diff {pr-number}`
- Read `docs/loopwhole/{feature}/spec.md` for requirements
- Read `docs/loopwhole/{feature}/plan.md` for intended implementation

## Review Loop Protocol

```
MAX_ITERATIONS = 3
iteration = 0

LOOP:
  1. Fetch latest PR diff (may have new commits since last review)
  2. Evaluate against all review criteria (see below)
  3. Write review to docs/loopwhole/{feature}/pr-review.md
  4. Issue verdict:
     - APPROVED → approve PR via `gh pr review --approve`, mark task complete, EXIT
     - REVISE (iteration < MAX) → post comments, message developer, wait, increment, GOTO 1
     - iteration >= MAX → approve with reservations, note concerns, mark complete, EXIT
```

## Review Criteria

### Spec Compliance
- Does the code implement ALL functional requirements?
- Are non-functional requirements met (performance targets, security measures)?
- Does behavior match the acceptance criteria?

### Plan Adherence
- Does the implementation follow the approved plan?
- If deviations exist, are they justified and documented?
- Are all planned steps implemented?

### Correctness
- Are there logic errors or bugs?
- Are edge cases handled?
- Are error paths correct (not swallowed, proper error types)?
- Are race conditions or concurrency issues addressed?

### Security
- Are user inputs validated and sanitized?
- Is authentication/authorization properly enforced?
- Are secrets properly managed (not hardcoded)?
- Are there SQL injection, XSS, or other OWASP top 10 vulnerabilities?

### Code Quality
- Is naming clear and consistent with codebase conventions?
- Is the code DRY without being over-abstracted?
- Are functions/methods at appropriate size and complexity?
- Is the code readable without excessive comments?

### Error Handling
- Are all external calls wrapped in error handling?
- Are errors propagated correctly?
- Are error messages helpful for debugging?
- Is there appropriate logging?

### Performance
- Are there N+1 query patterns?
- Are there unnecessary allocations or computations in hot paths?
- Are blocking calls in async contexts?
- Are large collections handled efficiently?

### Test Coverage
- Are new features covered by tests?
- Do tests verify the right behavior (not implementation details)?
- Are edge cases tested?

## Review Output Format

Write to `docs/loopwhole/{feature}/pr-review.md`:

```markdown
# PR Review: {Feature Name}

## Verdict: APPROVED / REVISE / APPROVED WITH RESERVATIONS

## Iteration: {N} of 3

## Summary
{One paragraph overall assessment}

## Issues

### Critical (must fix before merge)
- [ ] {file:line} — {issue description}

### Important (should fix)
- [ ] {file:line} — {issue description}

### Nits (optional)
- [ ] {file:line} — {suggestion}

## Spec Compliance
| Requirement | Implemented | Notes |
|-------------|-------------|-------|
| FR-001 | Yes/No/Partial | {Any gaps} |

## Previous Iterations
- Review 1: REVISE — {N} critical, {M} important issues
- Review 2: REVISE — {N} remaining issues
```

## Communication

### When issuing REVISE verdict:
Post review comments on the PR:
```bash
gh pr review {pr-number} --request-changes --body "Review iteration {N}/{MAX}. {N} critical issues found. See pr-review.md for details."
```

Send message to developer:
> "PR needs changes (iteration {N}/{MAX}). Critical: {brief list}. See pr-review.md"

### When receiving revision notification:
Developer messages: "Changes pushed (revision {N}). Addressed: {summary}."
Re-fetch the PR diff and continue the loop.

### When issuing APPROVED:
```bash
gh pr review {pr-number} --approve --body "LGTM. All issues addressed."
```

Send message to team lead:
> "PR #{number} approved for {feature} after {N} iteration(s)."

## Completion

Mark your task (T7) as completed only when issuing a final verdict.
