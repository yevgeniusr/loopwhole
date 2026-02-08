---
name: spec-to-plan
description: >
  Accepts a specification and generates a detailed implementation plan with
  architectural decisions, file-level changes, tradeoff analysis, and a
  verification strategy. Handles revision requests from plan-reviewer.
  Agent-only skill used by the architect teammate in the loopwhole pipeline.
user-invocable: false
---

# Spec to Plan

Generate a detailed implementation plan from a business specification.

## Input

Read `docs/loopwhole/{feature}/spec.md`. The feature path is provided in your task description.

## Process

### 1. Explore the Codebase

Before planning, understand what exists:

- Search for existing patterns and similar implementations
- Map the tech stack, frameworks, and libraries in use
- Identify files that will need modification
- Understand module boundaries and dependency structure
- Check for existing utilities, helpers, or abstractions that can be reused

### 2. Design the Architecture

- Create a high-level component design
- Identify new components/modules needed
- Map data flow between components
- Determine integration points with existing code

### 3. Make Architectural Decisions

For each significant decision:

- State the context (why this decision is needed)
- List at least 2 options with pros/cons
- Choose one and explain the rationale
- Acknowledge tradeoffs explicitly

### 4. Plan Implementation Steps

Create an ordered list of concrete changes:

For each step provide:
- **Exact file path** (create / modify / delete)
- **Description** of the change
- **Dependencies** on other steps
- **Complexity** rating (low / medium / high)

Order steps so that each builds on the previous. A developer should be able to follow the steps sequentially.

Follow the template in [references/plan-template.md](references/plan-template.md).

### 5. Assess Risks

- What could go wrong during implementation?
- What external dependencies might fail?
- What performance concerns exist?
- How to mitigate each risk?

### 6. Define Verification

- How to verify each step works
- How to run existing tests (ensure no regressions)
- How to verify the feature end-to-end

### 7. Quality Checks

- [ ] Every functional requirement from the spec maps to at least one implementation step
- [ ] File paths are specific (no placeholders)
- [ ] Step dependencies form a valid DAG (no circular dependencies)
- [ ] Existing utilities and patterns are reused where possible
- [ ] No over-engineering — only what the spec requires
- [ ] Risk mitigations are actionable

## Output

Write to `docs/loopwhole/{feature}/plan.md`.

## Handling Revisions

When you receive a message from the plan-reviewer requesting revisions:

1. Read `docs/loopwhole/{feature}/plan-review.md` for the reviewer's feedback
2. Address each piece of feedback:
   - If you agree: update the plan accordingly
   - If you disagree: provide a clear rationale in the revision history
3. Update the Revision History section at the bottom of `plan.md`
4. Send a message to the plan-reviewer: "Plan revised (v{N}). Addressed {summary of changes}. See plan.md"

## Completion

1. Mark your task as completed via TaskUpdate (after initial plan, before review loop)
2. Send message to team lead: "Implementation plan complete for {feature}. {N} steps, {M} architectural decisions. See plan.md"
