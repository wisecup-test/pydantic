---
version: 2
name: cross-cutting-before-implementing-code-that-relies-f4c3
description: "PyO3 Native Exception Integration: Before Implementing Code That Relies Pyo3"
metadata:
  actual:
    adr_id: f4c33e25-e2c0-4638-aa68-c497499285f4
    status: accepted
    candidate_group_id: 5a841024-6175-4988-b36f-1265f65dc8ee
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# PyO3 Native Exception Integration: Before Implementing Code That Relies Pyo3

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Native extension boundary modules handling input parsing, lookup paths, and arguments.
- Serialization filtering and schema extraction routines interfacing with the host runtime.

### Rules

- **R-F4C33E25-001** MUST: Before implementing code that relies on pyo3, developers MUST locate the project dependency manifest, inspect the authoritative resolution lock artifact to determine the exact locked version, and verify that all referenced interfaces exist in that version.

### Verify

- Discover the project manifest and execute the primary test suite targeting serialization filters and input contracts to verify exception emission.
- Inspect the workspace configuration and run the native compilation checks to confirm foreign function boundary type conformance.

**Accept when:**

- All unit and integration verification suites exercising invalid inputs confirm that pyo3::exceptions::PyValueError and pyo3::exceptions::PyTypeError are correctly raised.
- Compilation across the native module boundary passes without type mismatches or unhandled foreign function interface errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipeline executing verification suites against all supported host runtime targets.
- Verified by: Peer review verifying that host runtime exception types remain restricted to contract boundary interfaces.
- Violation handling: Changes introducing raw panic conversions or non-standard exception types at public boundary contracts are blocked until corrected.
- Exception process: Submit an architectural review request outlining the necessity for alternate exception types or infallible boundary contracts, requiring approval from maintainers.
</enforcement>
