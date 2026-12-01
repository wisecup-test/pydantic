---
version: 2
name: cross-cutting-type-serializers-managing-references-pyt-b70d
description: "PyO3 Library Adoption for Native Python Runtime Interoperability: Type Serializers Managing References Python Objects"
metadata:
  actual:
    adr_id: b70d11f2-f673-4bd4-ad65-ceae652145d8
    status: accepted
    candidate_group_id: 8d2560a2-8a5b-4468-bf58-de7dac842185
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# PyO3 Library Adoption for Native Python Runtime Interoperability: Type Serializers Managing References Python Objects

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- All native modules, validators, and serializers that directly inspect, instantiate, or serialize Python runtime objects.
- Boundary layers handling conversion between native core types and interpreter dictionaries, generators, models, and nullable types.

### Rules

- **R-B70D11F2-001** MUST: Type serializers managing references to Python objects MUST implement garbage collection traversal protocols using pyo3::gc::PyVisit and handle traversal errors via pyo3::PyTraverseError to prevent memory leaks in cyclic reference graphs.

### Verify

- Discover the native build runner from repository manifests and execute the test suite covering validation and serialization.
- Discover and run the project native lint and static analysis scripts to verify adherence to binding safety constraints.

**Accept when:**

- Native extension bindings compile successfully against the resolved dependency version without unsafe foreign function warnings.
- All test suites for validators and serializers pass with verified garbage collection traversal and zero reference leaks.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks verifying binding compilation without warnings.
- Verified by: Automated test suites covering validation and serialization across supported interpreter environments.
- Verified by: Peer code review auditing all native modules interfacing with the interpreter runtime.
- Violation handling: Pull requests introducing unmanaged native bindings that bypass pyo3 abstractions will be blocked during review.
- Violation handling: Test failures in cyclic reference collection or serialization pipelines halt release qualification.
- Exception process: Architectural exceptions require approval from core maintainers alongside documented justification and safety audits.
</enforcement>
