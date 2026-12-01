---
version: 2
name: cross-cutting-pybacked-pybackedstr-runtime-string-hand-f5a0
description: "Adoption of pyo3::pybacked::PyBackedStr for Runtime String Handling: When Adopting Updating Versioned Dependencies Consumer"
metadata:
  actual:
    adr_id: f5a0285d-7eba-4736-9216-b33a69dda141
    status: accepted
    candidate_group_id: 9f4f313b-2ef3-49f0-87f9-77a6f0c97aea
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of pyo3::pybacked::PyBackedStr for Runtime String Handling: When Adopting Updating Versioned Dependencies Consumer

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Core validator implementations processing arguments and input data structures.
- Serializer implementations managing field keys and model extraction.
- Error handling modules constructing location paths and error descriptions from input structures.

### Rules

- **R-F5A0285D-001** MUST: When adopting or updating versioned dependencies, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version prior to implementation.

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
