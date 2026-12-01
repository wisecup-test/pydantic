---
version: 2
name: 8d01488a-a466-49d6-b9fe-7d74d8c10c9f-adoption-of-pyo3-pybacked-pybackedstr-for-runtime-string-handling-internal-processing-pipelines-not-convert-pyo3
description: "Adoption of pyo3::pybacked::PyBackedStr for Runtime String Handling: Internal Processing Pipelines Not Convert Pyo3"
metadata:
  actual:
    adr_id: 8d01488a-a466-49d6-b9fe-7d74d8c10c9f
    status: accepted
    candidate_group_id: 9f4f313b-2ef3-49f0-87f9-77a6f0c97aea
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of pyo3::pybacked::PyBackedStr for Runtime String Handling: Internal Processing Pipelines Not Convert Pyo3

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- Data processing pipelines frequently ingest, inspect, and transform string data received across the language boundary from an external runtime.
- Allocating owned standard string instances for every field name, argument identifier, and error location creates measurable memory churn and slows validation pipelines.
- Directly borrowed string references require explicit lifetime annotations that cascade across validator, serializer, and error reporting data types, impairing ergonomics.

## Problem Statement

Crossing the boundary between an interpreted runtime and compiled core logic requires handling string data efficiently; naive conversions to owned strings introduce redundant memory allocations, while raw lifetime-bound string slices complicate struct definitions across validation, serialization, and error recording domains.

## Decision

- **R-8D01488A-001** MUST_NOT: Internal processing pipelines MUST NOT convert pyo3::pybacked::PyBackedStr to standard heap-allocated string types unless crossing an external boundary where runtime backing references cannot be safely maintained.

## Policy Block

In scope:

- Core validator implementations processing arguments and input data structures.
- Serializer implementations managing field keys and model extraction.
- Error handling modules constructing location paths and error descriptions from input structures.

Out of scope:

- Standalone utilities operating completely independent of foreign runtime objects.
- External export interfaces where foreign runtime backing references cannot be safely maintained.

## Rationale

- Evidence across validators, serializers, and error locators shows consistent reliance on pyo3::pybacked::PyBackedStr to hold string references without separate heap allocations.
- Adopting PyBackedStr enables structs to hold string data without propagating pervasive explicit lifetime annotations throughout the codebase.
- The pattern provides deterministic reference-counted ownership of foreign runtime string buffers, balancing execution performance with architectural ergonomics.

## Consequences

Positive:

- Eliminates heap allocation and string duplication overhead when capturing runtime string data into core structures.
- Provides immutable, self-contained string storage without propagating explicit lifetime parameters through complex struct hierarchies.
- Maintains memory safety and reference counting guarantees backed by the foreign runtime object lifecycle.

Negative:

- Structs storing PyBackedStr instances retain an internal reference to the underlying runtime object, delaying garbage collection if held indefinitely.
- Code interfacing with these structures requires awareness of runtime interop constraints rather than using only pure standard library types.

## Alternatives

- Standard heap-allocated string storage (rejected)
  Rejected because: Introduces unnecessary memory allocations and copying overhead on every string boundary crossing from the dynamic runtime.
  When valid: Valid when strings must outlive runtime contexts or cross boundaries where runtime-backed references cannot be safely maintained.
- Direct borrowed string slices with explicit lifetime parameters (rejected)
  Rejected because: Propagating explicit lifetime annotations throughout complex nested validator and serializer structures introduces substantial structural friction and limits struct storage flexibility.
  When valid: Valid for transient function arguments that do not need to be stored inside long-lived records or builders.

## Risks

- Retaining PyBackedStr references in long-lived caches could unintentionally prolong the lifetime of underlying foreign runtime objects.
  Mitigation: Ensure validator, serializer, and error structures holding PyBackedStr are scoped to active requests and dropped promptly.
  Owner: engineering team
- Potential breaking changes in interop library APIs across major dependency updates.
  Mitigation: Enforce lock-file inspection and verify API compatibility against resolved versions before upgrading interop dependencies.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure that structures storing PyBackedStr instances are dropped as soon as processing completes to allow foreign runtime resources to be reclaimed.
- Rely on dereferenced string slice views for transient comparisons within local function execution scopes rather than converting to owned strings.

## Continuation Context

Verify commands:

- Discover the project build tool and execute the standard test suite to verify string handling and memory safety across all validation and serialization pathways.
- Discover the project static analysis and linting configuration to verify that string conversions comply with zero-copy reference requirements.

Accept when:

- All unit and integration test suites pass with zero memory regressions and correct string value propagation across runtime boundaries.
- Static analysis checks pass with no unauthorized heap string allocations detected in performance-critical validation and serialization pathways.

## Enforcement

- Verified by: Continuous integration pipelines executing automated test suites across supported execution environments.
- Verified by: Static code analysis and linting rules that flag unnecessary string conversions in core modules.
- Verified by: Peer review during pull requests affecting validation, serialization, or error location modules.
- Violation handling: Pull requests introducing unnecessary string cloning or heap allocation on runtime inputs will be blocked during review.
- Violation handling: Identified regressions in memory usage or allocation benchmarks will require remediation prior to merging.
- Exception process: Exceptions must be documented in code review with benchmarks demonstrating why owned allocation or alternative referencing is required.
- Exception process: Architectural lead approval is required before bypassing PyBackedStr in core validation or serialization interfaces.
