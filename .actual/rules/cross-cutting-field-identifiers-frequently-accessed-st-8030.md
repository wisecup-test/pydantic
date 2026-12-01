---
version: 2
name: cross-cutting-field-identifiers-frequently-accessed-st-8030
description: "Adoption of pyo3 for Native Type Serialization: Field Identifiers Frequently Accessed String Keys"
metadata:
  actual:
    adr_id: 80303267-fa6d-4e8d-9a1b-b0e1db1378e7
    status: accepted
    candidate_group_id: 848dccc7-0ba3-4199-9cb4-5db0767f584c
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/type_serializers/**
---

# Adoption of pyo3 for Native Type Serialization: Field Identifiers Frequently Accessed String Keys

Scope: applies to `pydantic-core/src/serializers/type_serializers/**`.

These rules are ALWAYS ACTIVE for:
- Native type serialization implementations requiring communication with the host interpreter runtime.
- Modules defining type serializers, field builders, and schema definitions that exchange structured data with host runtime objects.

### Rules

- **R-80303267-001** SHOULD: Field identifiers and frequently accessed string keys in serializers SHOULD utilize pyo3::intern or pyo3::pybacked::PyBackedStr to minimize allocations across serialization cycles.

### Verify

- Discover the project build and test runner from the repository configuration and run the test suite covering serialization modules.
- Discover the static analysis and linter configuration from the repository and execute verification across native serialization source files.

**Accept when:**

- All serialization test suites pass without memory access violations or reference counting panics.
- Static analysis checks pass with zero unresolved warnings or interface mismatches.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines executing build, test, and static verification suites.
- Verified by: Peer code review validating correct usage of pyo3 conversion and garbage collection visitor interfaces.
- Violation handling: Build or pull request rejection upon compilation failure, static analysis error, or test regression.
- Violation handling: Mandatory remediation of improper raw pointer usage or missing garbage collection visitor implementations before merging.
- Exception process: Exceptions for performance-critical micro-optimizations bypassing standard abstractions require technical lead review and documented benchmark justification.
</enforcement>
