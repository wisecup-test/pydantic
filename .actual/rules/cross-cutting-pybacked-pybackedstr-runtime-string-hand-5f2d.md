---
version: 2
name: cross-cutting-pybacked-pybackedstr-runtime-string-hand-5f2d
description: "Adoption of pyo3::pybacked::PyBackedStr for Runtime String Handling: Validator Serializer Components Pass Pyo3 Pybacked"
metadata:
  actual:
    adr_id: 5f2d6576-9a66-4755-b61c-6122d9539342
    status: accepted
    candidate_group_id: 9f4f313b-2ef3-49f0-87f9-77a6f0c97aea
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of pyo3::pybacked::PyBackedStr for Runtime String Handling: Validator Serializer Components Pass Pyo3 Pybacked

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Core validator implementations processing arguments and input data structures.
- Serializer implementations managing field keys and model extraction.
- Error handling modules constructing location paths and error descriptions from input structures.

### Rules

- **R-5F2D6576-001** SHOULD: Validator and serializer components SHOULD pass pyo3::pybacked::PyBackedStr instances across internal pipeline boundaries to avoid cloning string data during validation or serialization workflows.

### Verify

- Discover the project build tool and execute the standard test suite to verify string handling and memory safety across all validation and serialization pathways.
- Discover the project static analysis and linting configuration to verify that string conversions comply with zero-copy reference requirements.

**Accept when:**

- All unit and integration test suites pass with zero memory regressions and correct string value propagation across runtime boundaries.
- Static analysis checks pass with no unauthorized heap string allocations detected in performance-critical validation and serialization pathways.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration pipelines executing automated test suites across supported execution environments.
- Verified by: Static code analysis and linting rules that flag unnecessary string conversions in core modules.
- Verified by: Peer review during pull requests affecting validation, serialization, or error location modules.
- Violation handling: Pull requests introducing unnecessary string cloning or heap allocation on runtime inputs will be blocked during review.
- Violation handling: Identified regressions in memory usage or allocation benchmarks will require remediation prior to merging.
- Exception process: Exceptions must be documented in code review with benchmarks demonstrating why owned allocation or alternative referencing is required.
- Exception process: Architectural lead approval is required before bypassing PyBackedStr in core validation or serialization interfaces.
</enforcement>
