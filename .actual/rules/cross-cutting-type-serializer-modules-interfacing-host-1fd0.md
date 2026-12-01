---
version: 2
name: cross-cutting-type-serializer-modules-interfacing-host-1fd0
description: "Adoption of pyo3 for Native Type Serialization: Type Serializer Modules Interfacing Host Runtime"
metadata:
  actual:
    adr_id: 1fd08d4f-dd35-4678-a8ba-e76f115fefc4
    status: accepted
    candidate_group_id: 848dccc7-0ba3-4199-9cb4-5db0767f584c
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/type_serializers/**
---

# Adoption of pyo3 for Native Type Serialization: Type Serializer Modules Interfacing Host Runtime

Scope: applies to `pydantic-core/src/serializers/type_serializers/**`.

These rules are ALWAYS ACTIVE for:
- Native type serialization implementations requiring communication with the host interpreter runtime.
- Modules defining type serializers, field builders, and schema definitions that exchange structured data with host runtime objects.

### Rules

- **R-1FD08D4F-001** MUST: All type serializer modules interfacing with host runtime object representations MUST use pyo3 bindings to execute runtime interoperation, object conversion, and memory management.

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
