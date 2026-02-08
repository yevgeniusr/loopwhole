# Test Case Suite: {Feature Name}

## Coverage Matrix

| Requirement | Test Cases | Coverage |
|-------------|-----------|----------|
| FR-001 | TC-001, TC-002 | Full |
| FR-002 | TC-003 | Full |
| NFR-001 | TC-PERF-001 | Full |

## Test Cases

### TC-001: {Test Case Title}

- **Category**: Unit / Integration / E2E / Performance / Security
- **Priority**: P0 / P1 / P2 / P3
- **Linked Requirements**: FR-001
- **Preconditions**:
  - {Required state or setup}
  - {Test data needed}
- **Steps**:
  1. {Action to perform}
     - **Expected**: {Verifiable outcome}
  2. {Action to perform}
     - **Expected**: {Verifiable outcome}
  3. {Action to perform}
     - **Expected**: {Verifiable outcome}
- **Postconditions**:
  - {System state after test}
  - {Cleanup if needed}

### TC-002: {Test Case Title}

{Same structure as above}

## Edge Case Tests

### TC-EDGE-001: {Edge Case Description}

- **Category**: Unit / Integration
- **Priority**: P1
- **Linked Requirements**: FR-001
- **Preconditions**: {Setup for edge case}
- **Steps**:
  1. {Trigger edge case condition}
     - **Expected**: {System handles gracefully}
- **Notes**: {Why this edge case matters}

## Non-Functional Tests

### TC-PERF-001: {Performance Test Title}

- **Category**: Performance
- **Priority**: P1
- **Linked Requirements**: NFR-001
- **Benchmark**: {e.g., Response time < 200ms for 95th percentile}
- **Load Profile**: {e.g., 100 concurrent users}
- **Steps**:
  1. {Setup load test}
  2. {Run benchmark}
     - **Expected**: {Meets threshold}

### TC-SEC-001: {Security Test Title}

- **Category**: Security
- **Priority**: P0
- **Linked Requirements**: NFR-002
- **Attack Vector**: {e.g., SQL injection, XSS}
- **Steps**:
  1. {Attempt malicious input}
     - **Expected**: {Input rejected/sanitized}

## Test Data Requirements

| Data | Description | Source |
|------|-------------|--------|
| {Test user} | {Valid user account} | {Fixture/seed} |
| {Invalid input} | {Boundary value} | {Generated} |
