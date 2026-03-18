# Module-Aware ServiceCollection — Test Plan

## What This Document Covers

Every test case mapped to a behavioral spec item, guardrail, or edge case. Organized by component.

## Format

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-REG-001 | Registration | Non-keyed Add in module context produces compound key | B-REG-1 | P0 |
| T-REG-002 | Registration | Keyed Add in module context preserves original key in compound | B-REG-2 | P0 |
| T-GUARD-001 | Guardrail | Protected type throws from module context | G-REG-1 | P0 |
| T-EDGE-001 | Edge Case | Open generic in module context | EC-001 | P1 |
| ... | | | | |

## Priority Definitions

- **P0:** Must pass before any PR is merged. Launch blocker.
- **P1:** Must pass before release. Important but not blocking development.
- **P2:** Should pass. Documents known behavior. Can be deferred.

## Test Structure

Tests organized by:
1. Registration tests (T-REG-XXX)
2. Resolution tests (T-RES-XXX)
3. Guardrail tests (T-GUARD-XXX)
4. Scope tests (T-SCOPE-XXX)
5. IEnumerable tests (T-ENUM-XXX)
6. Edge case tests (T-EDGE-XXX)
7. Performance tests (T-PERF-XXX)
8. Integration tests (T-INT-XXX)