# Specification: {Feature Name}

## Overview

### Problem Statement
{What problem does this feature solve?}

### Goals
- {Goal 1}
- {Goal 2}

### Non-Goals
- {What is explicitly out of scope}

## User Stories

- US-001: As a {role}, I want {goal}, so that {benefit}
- US-002: As a {role}, I want {goal}, so that {benefit}

## Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-001 | {Requirement description} | P0/P1/P2 | {Any notes} |
| FR-002 | {Requirement description} | P0/P1/P2 | {Any notes} |

## Non-Functional Requirements

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-001 | Performance | {e.g., Response time < 200ms} |
| NFR-002 | Security | {e.g., All inputs sanitized} |
| NFR-003 | Accessibility | {e.g., WCAG 2.1 AA compliance} |

## Data Model

### Entities

#### {Entity Name}
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Unique identifier |
| {field} | {type} | {constraints} | {description} |

### Relationships
- {Entity A} has many {Entity B}
- {Entity C} belongs to {Entity D}

## API Surface

### {Endpoint Name}
- **Method**: GET/POST/PUT/DELETE
- **Path**: `/api/v1/{resource}`
- **Auth**: Required/Optional
- **Request Body**: `{ field: type }`
- **Response**: `{ field: type }`
- **Error Codes**: 400, 401, 404, 500

## Edge Cases & Error States

| Scenario | Expected Behavior |
|----------|-------------------|
| {Edge case description} | {How the system should respond} |
| {Error condition} | {Error message and recovery} |

## Assumptions

- {Assumption 1: Decision made in absence of explicit guidance}
- {Assumption 2}

## Open Questions

- [ ] {Question that needs user/stakeholder input}
- [ ] {Ambiguity that could affect implementation}

## Acceptance Criteria

- [ ] AC-001: {Testable criterion that proves the feature works}
- [ ] AC-002: {Another criterion}
- [ ] AC-003: All functional requirements FR-XXX through FR-XXX are implemented
- [ ] AC-004: All P0 test cases pass
