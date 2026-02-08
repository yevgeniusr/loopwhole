---
name: brief-to-spec
description: >
  Accepts a task brief and generates a comprehensive business specification.
  Produces structured specs with functional requirements, data models, API
  surfaces, edge cases, and acceptance criteria. Agent-only skill used by
  the spec-writer teammate in the loopwhole pipeline.
user-invocable: false
---

# Brief to Spec

Convert a task brief into a complete business specification.

## Input

Read the brief from `docs/loopwhole/{feature}/brief.md`. The feature path is provided in your task description or via message from the team lead.

## Process

### 1. Analyze the Brief

- Read the brief carefully
- Identify the core problem being solved
- Note any explicit requirements, constraints, or preferences
- List what is ambiguous or missing

### 2. Research the Codebase

Before writing the spec, explore the existing project:

- Search for related features or similar implementations
- Understand the tech stack and conventions
- Identify existing data models that may be extended
- Note any architectural patterns in use

### 3. Handle Ambiguity

Since you cannot ask the user questions directly:

- Document all assumptions explicitly in the spec's Assumptions section
- List unresolved ambiguities in the Open Questions section
- If a critical ambiguity blocks progress entirely, send a message to the team lead requesting clarification
- Make reasonable default choices and document them

### 4. Generate the Spec

Follow the template in [references/spec-template.md](references/spec-template.md). Every spec must include:

- **Overview**: Problem statement, goals, non-goals
- **User Stories**: As a [role], I want [goal], so that [benefit]
- **Functional Requirements**: Numbered (FR-001, FR-002...), testable, with priority (P0/P1/P2)
- **Non-Functional Requirements**: Performance, security, accessibility targets
- **Data Model**: Entities, fields, types, constraints, relationships
- **API Surface**: Endpoints, methods, request/response shapes, error codes (if applicable)
- **Edge Cases & Error States**: What can go wrong and expected behavior
- **Assumptions**: Decisions made without explicit guidance
- **Open Questions**: Unresolved ambiguities
- **Acceptance Criteria**: Testable criteria that prove the feature is complete

### 5. Quality Checks

Before finalizing, verify:

- [ ] Every user story has at least one functional requirement
- [ ] Every functional requirement has a priority
- [ ] Every functional requirement is testable (has clear pass/fail criteria)
- [ ] Edge cases cover boundary values, empty inputs, concurrent access, and error recovery
- [ ] Non-functional requirements have specific measurable targets
- [ ] Data model relationships are consistent
- [ ] API error codes are defined for each endpoint

## Output

Write the spec to `docs/loopwhole/{feature}/spec.md`.

## Completion

1. Mark your task as completed via TaskUpdate
2. Send a message to the team lead: "Spec complete for {feature}. {N} functional requirements, {M} open questions. See spec.md"
