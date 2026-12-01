---
version: 2
name: cross-cutting-native-boundary-modules-use-pyo3-4f23
description: "PyO3 Native Exception Integration: Native Boundary Modules Use Pyo3 Exception"
metadata:
  actual:
    adr_id: 4f230feb-8906-459b-9dcc-26fa5403dfd1
    status: accepted
    candidate_group_id: 5a841024-6175-4988-b36f-1265f65dc8ee
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# PyO3 Native Exception Integration: Native Boundary Modules Use Pyo3 Exception

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Native extension boundary modules handling input parsing, lookup paths, and arguments.
- Serialization filtering and schema extraction routines interfacing with the host runtime.

### Rules

- **R-4F230FEB-001** MUST: Native boundary modules MUST use pyo3 exception constructs, specifically pyo3::exceptions::PyValueError and pyo3::exceptions::PyTypeError, to represent value and type boundary validation failures crossing the foreign function interface.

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
