---
version: 2
name: cross-cutting-lookup-key-lookuppath-structured-input-a9a1
description: "Adoption of crate::lookup_key::LookupPath for Structured Input Key Navigation: Before Implementing Updating Any Component That"
metadata:
  actual:
    adr_id: a9a163f8-5fb3-412a-b843-86a940f05c04
    status: accepted
    candidate_group_id: 964ea4be-7fc7-43ed-9b91-fd79f158c67c
  scope:
    root: .
    paths:
      - pydantic-core/src/input/**
---

# Adoption of crate::lookup_key::LookupPath for Structured Input Key Navigation: Before Implementing Updating Any Component That

Scope: applies to `pydantic-core/src/input/**`.

These rules are ALWAYS ACTIVE for:
- Input data processing modules and input validation traits requiring key extraction or nested path traversal
- Concrete input handlers adapting specific data formats to core validation contracts

### Rules

- **R-A9A163F8-001** MUST: Before implementing or updating any component that integrates with external runtime dependencies, the consumer MUST inspect the repository lock artifact to determine and verify the exact resolved version.

### Verify

- Discover and run the project static analysis and test validation suite to verify LookupPath integration across input handlers.
- Execute the repository benchmark suite to ensure LookupPath field resolution satisfies performance criteria.

**Accept when:**

- All input handler test suites execute and pass without path resolution regressions.
- Static contract verification confirms all field navigation calls dispatch through crate::lookup_key::LookupPath.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks verifying compile-time trait implementations
- Verified by: Peer code review auditing input handler path delegation
- Violation handling: Pull requests bypassing crate::lookup_key::LookupPath for nested key extraction will be blocked during review.
- Exception process: Exceptions require submission of an architectural rationale to the Core Engine Team demonstrating measurable performance benefits for specialized input representations.
</enforcement>
