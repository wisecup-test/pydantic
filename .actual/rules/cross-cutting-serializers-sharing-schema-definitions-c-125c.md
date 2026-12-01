---
version: 2
name: cross-cutting-serializers-sharing-schema-definitions-c-125c
description: "Adoption of pyo3 for Native Type Serialization: Serializers Sharing Schema Definitions Cached State"
metadata:
  actual:
    adr_id: 125c72d1-2428-4b91-9cf1-9ed328d82f91
    status: accepted
    candidate_group_id: 848dccc7-0ba3-4199-9cb4-5db0767f584c
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/type_serializers/**
---

# Adoption of pyo3 for Native Type Serialization: Serializers Sharing Schema Definitions Cached State

Scope: applies to `pydantic-core/src/serializers/type_serializers/**`.

These rules are ALWAYS ACTIVE for:
- Native type serialization implementations requiring communication with the host interpreter runtime.
- Modules defining type serializers, field builders, and schema definitions that exchange structured data with host runtime objects.

### Rules

- **R-125C72D1-001** SHOULD: Serializers sharing schema definitions or cached state SHOULD coordinate with std::sync::Arc and std::borrow::Cow rather than allocating duplicate native structures.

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
