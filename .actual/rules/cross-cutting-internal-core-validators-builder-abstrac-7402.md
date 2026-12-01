---
version: 2
name: cross-cutting-internal-core-validators-builder-abstrac-7402
description: "Adoption of pyo3 for Foreign Runtime Type Conversion and Boundary Marshaling: Internal Core Validators Builder Abstractions Not"
metadata:
  actual:
    adr_id: 7402cffb-e0b8-4c08-a6f1-bd032d8e3782
    status: accepted
    candidate_group_id: 7eeff079-8900-4ac8-8d93-1a68a48ddb1e
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of pyo3 for Foreign Runtime Type Conversion and Boundary Marshaling: Internal Core Validators Builder Abstractions Not

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Modules responsible for boundary data exchange between native core routines and host language runtimes
- Public return enumerations and validation structures that produce host runtime objects

### Rules

- **R-7402CFFB-001** MUST_NOT: Internal core validators and builder abstractions MUST_NOT expose pyo3 types directly within their core internal business logic, confining foreign runtime dependencies strictly to boundary definitions and conversion layers.

### Verify

- Discover the workspace dependency manifest and verify that the pyo3 dependency declaration matches the locked resolution.
- Discover and run the project compilation and test suites to verify that all IntoPyObject implementations and conversion traits compile without warnings or errors.
- Discover and run cross-boundary integration tests to ensure data marshaling between native types and host runtime objects functions correctly.

**Accept when:**

- All modules importing pyo3 compile successfully against the exact version resolved in the repository lock artifact.
- All public return types designated for foreign runtime exposure derive IntoPyObject and pass boundary roundtrip test cases.
- Automated test suites confirm that validation outputs marshaled through pyo3::types::PyDict and pyo3::IntoPyObjectExt match expected host schemas.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated compilation and test suites
- Verified by: Peer code review checking adherence to boundary isolation and derive usage
- Violation handling: Pull requests introducing raw foreign pointer handling or unapproved conversion patterns will be blocked from merging.
- Violation handling: Violations detected during code review must be refactored to use standard pyo3 conversion traits before approval.
- Exception process: Architectural exceptions require formal review and approval by the engineering team with documented justification for custom boundary handling.
</enforcement>
