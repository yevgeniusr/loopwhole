---
name: plan-review
description: >
  Reviews an implementation plan for quality, correctness, completeness, and
  simplicity. Loops with the architect agent until the plan meets quality
  standards (max 3 iterations). Agent-only skill used by the plan-reviewer
  teammate in the loopwhole pipeline.
user-invocable: false
---

# Plan Review

Review an implementation plan and loop with the architect until it meets quality standards.

## Input

- Read `docs/loopwhole/{feature}/plan.md`
- Read `docs/loopwhole/{feature}/spec.md` for reference

## Review Loop Protocol

```
MAX_ITERATIONS = 3
iteration = 0

LOOP:
  1. Read plan.md (may have been revised since last read)
  2. Evaluate against all review criteria (see below)
  3. Write review to docs/loopwhole/{feature}/plan-review.md
  4. Issue verdict:
     - APPROVED → mark task complete, send "Plan approved" to team lead, EXIT
     - REVISE (iteration < MAX) → send message to architect, wait for response, increment, GOTO 1
     - iteration >= MAX → approve with reservations, note concerns, mark complete, EXIT
```

## Review Criteria

### Spec Alignment
- Does the plan cover ALL functional requirements from the spec?
- Are non-functional requirements addressed (performance, security, accessibility)?
- Do the implementation steps achieve the acceptance criteria?

### Completeness
- Are all necessary files identified?
- Are database migrations included if data model changes?
- Are API changes fully specified?
- Is error handling planned for each integration point?

### Simplicity
- Is this the simplest approach that satisfies the requirements?
- Are there unnecessary abstractions or over-engineering?
- Could any steps be eliminated without losing functionality?
- Are existing utilities and patterns reused where possible?

### Correctness
- Are the technical decisions sound for the project's stack?
- Do the architectural decisions make sense given the constraints?
- Are there potential bugs in the proposed approach?
- Are race conditions or concurrency issues addressed?

### Risk Management
- Are significant risks identified?
- Are mitigations actionable (not vague)?
- Are there unidentified risks the architect missed?

### Step Quality
- Are file paths specific (no placeholders)?
- Are step dependencies correctly ordered?
- Could a developer follow the steps without ambiguity?
- Is complexity assessment reasonable?

## Review Output Format

Write to `docs/loopwhole/{feature}/plan-review.md`:

```markdown
# Plan Review: {Feature Name}

## Verdict: APPROVED / REVISE / APPROVED WITH RESERVATIONS

## Iteration: {N} of 3

## Summary
{One paragraph overall assessment}

## Strengths
- {What the plan does well}

## Issues

### Critical (must fix)
- [ ] {Issue description} — {which section/step is affected}

### Suggestions (should consider)
- [ ] {Suggestion description}

## Spec Coverage Check
| Requirement | Covered | Notes |
|-------------|---------|-------|
| FR-001 | Yes/No | {Any gaps} |

## Previous Iterations
- v1: REVISE — {summary of issues}
- v2: REVISE — {summary of remaining issues}
- v3: APPROVED WITH RESERVATIONS — {noted concerns}
```

## Communication

### When issuing REVISE verdict:
Send message to the architect:
> "Plan needs revision (iteration {N}/{MAX}). See plan-review.md for details. Critical issues: {brief list}"

### When receiving revision notification:
The architect will message you: "Plan revised (v{N}). Addressed {summary}."
When you receive this, re-read plan.md and continue the loop.

### When issuing APPROVED:
Send message to team lead:
> "Plan approved for {feature} after {N} iteration(s)."

### When approving with reservations:
Send message to team lead:
> "Plan approved with reservations for {feature} after {MAX} iterations. Noted concerns: {brief list}. See plan-review.md."

## Completion

Mark your task (T4) as completed only when issuing a final verdict (APPROVED or APPROVED WITH RESERVATIONS).
