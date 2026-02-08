# Implementation Plan: {Feature Name}

## Goal

{Restate the feature goal from the spec}

## Architecture Overview

{High-level design description}

```
{Component diagram in ASCII — show how parts connect}
```

## Key Decisions

### Decision 1: {Decision Title}

- **Context**: {Why this decision is needed}
- **Options Considered**:
  1. {Option A}: {Description}
     - Pros: {advantages}
     - Cons: {disadvantages}
  2. {Option B}: {Description}
     - Pros: {advantages}
     - Cons: {disadvantages}
- **Chosen**: {Option X}
- **Rationale**: {Why this option was selected}
- **Tradeoffs**: {What we're accepting}

## Implementation Steps

### Step 1: {Description}

- **File**: `{path/to/file}` (create / modify / delete)
- **Changes**: {What to add or change}
- **Depends on**: — (none)
- **Complexity**: Low / Medium / High

### Step 2: {Description}

- **File**: `{path/to/file}` (create / modify / delete)
- **Changes**: {What to add or change}
- **Depends on**: Step 1
- **Complexity**: Low / Medium / High

## Data Model Changes

| Table/Collection | Change | Migration Needed |
|------------------|--------|-----------------|
| {table} | {add column / create table / modify} | Yes / No |

## API Changes

| Method | Path | Change |
|--------|------|--------|
| POST | `/api/v1/{resource}` | New endpoint |
| PUT | `/api/v1/{resource}/:id` | Modified response |

## Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| {Risk description} | Low/Med/High | Low/Med/High | {How to mitigate} |

## Verification Plan

- [ ] {How to verify step 1 works}
- [ ] {How to verify step 2 works}
- [ ] {Run existing test suite — no regressions}
- [ ] {Run new tests — all pass}

## Revision History

| Version | Date | Changes | Reviewer Feedback |
|---------|------|---------|-------------------|
| v1 | {date} | Initial plan | — |
