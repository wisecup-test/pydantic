---
version: 2
name: f4c33e25-e2c0-4638-aa68-c497499285f4-pyo3-native-exception-integration-before-implementing-code-that-relies-pyo3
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- Native extension modules must propagate domain validation and serialization failures across language boundaries using host runtime exception protocols.
- Core validation abstractions require consistent error signaling mechanisms when input arguments or key lookup paths fail preconditions.
- Serialization filtering mechanisms require standardized error propagation when schema validation or filter lookup operations fail.
- Cross-boundary exception handling must avoid custom error serialization layers by directly employing host runtime exception types.

## Problem Statement

Native core modules performing data validation, argument parsing, and serialization filtering must convey runtime errors to the host runtime without losing semantic error categories. Without standardized boundary exception types, internal failures risk untyped panic states, inconsistent error string representations, or complex intermediate mapping layers that degrade performance and interoperability.

## Decision

- **R-F4C33E25-001** MUST: Before implementing code that relies on pyo3, developers MUST locate the project dependency manifest, inspect the authoritative resolution lock artifact to determine the exact locked version, and verify that all referenced interfaces exist in that version.

## Policy Block

In scope:

- Native extension boundary modules handling input parsing, lookup paths, and arguments.
- Serialization filtering and schema extraction routines interfacing with the host runtime.

Out of scope:

- Pure internal data transformations that do not cross foreign function boundaries.
- Independent format parsers operating without host runtime bindings.

Exceptions:

- **EXC-20-001** A module requires infallible processing where return types explicitly specify an infallible conversion contract.
  Approval: Architecture review by the native extensions team.
  Documentation: Document the infallible guarantee and internal safety invariants within module contract documentation.

## Rationale

- Adopting pyo3 exception bindings across input contracts and serialization filters standardizes host error semantics, ensuring client code receives native exception objects.
- Direct usage of pyo3::exceptions::PyValueError and pyo3::exceptions::PyTypeError removes the overhead and fragility of manual error code mapping across the foreign function boundary.
- Evidence from both serialization filtering and abstract input processing demonstrates consistent reliance on pyo3 exception primitives alongside pyo3::intern for performance-critical lookups.

## Consequences

Positive:

- Uniform exception semantics across all native data validation and serialization entry points.
- Direct translation of validation failures into host runtime exception objects without intermediate parsing.
- Optimized identifier lookups via pyo3::intern reducing allocation overhead during filter execution.

Negative:

- Direct coupling of core validation and filtering contracts to the pyo3 runtime crate.
- Increased compilation dependency on host runtime development headers and foreign function interfaces.

## Alternatives

- Custom C-compatible foreign function interface error codes and string buffers (rejected)
  Rejected because: Requires manual translation layers, increases runtime memory allocation overhead, and bypasses native host exception propagation mechanisms.
  When valid: Valid when constructing host-agnostic dynamic libraries that must interface with multiple disparate language runtimes simultaneously.
- Unstructured panic handling with host boundary catch routines (rejected)
  Rejected because: Prevents granular error categorization, incurs overhead during failure recovery, and complicates boundary stack unwinding.
  When valid: Valid solely for fatal and unrecoverable internal invariant corruptions.

## Risks

- API shifts across major versions of the foreign function binding framework could break exception constructors or interning signatures.
  Mitigation: Strictly adhere to the lock-version grounding policy by verifying exact interfaces in the locked resolution artifact before upgrades.
  Owner: engineering team
- Misuse of host exception types within deep non-boundary internal logic coupling domain algorithms to host runtime types.
  Mitigation: Enforce architectural boundaries where host exception types are instantiated only at public contract and interface mapping layers.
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
- Ensure that error types returned from public contract functions implement conversions into pyo3::exceptions::PyValueError or pyo3::exceptions::PyTypeError.
- Apply pyo3::intern to static lookup keys and recurring string attributes during contract initialization rather than repeatedly interning per request.

## Continuation Context

Verify commands:

- Discover the project manifest and execute the primary test suite targeting serialization filters and input contracts to verify exception emission.
- Inspect the workspace configuration and run the native compilation checks to confirm foreign function boundary type conformance.

Accept when:

- All unit and integration verification suites exercising invalid inputs confirm that pyo3::exceptions::PyValueError and pyo3::exceptions::PyTypeError are correctly raised.
- Compilation across the native module boundary passes without type mismatches or unhandled foreign function interface errors.

## Enforcement

- Verified by: Continuous integration pipeline executing verification suites against all supported host runtime targets.
- Verified by: Peer review verifying that host runtime exception types remain restricted to contract boundary interfaces.
- Violation handling: Changes introducing raw panic conversions or non-standard exception types at public boundary contracts are blocked until corrected.
- Exception process: Submit an architectural review request outlining the necessity for alternate exception types or infallible boundary contracts, requiring approval from maintainers.
