---
version: 2
name: b16e6708-5372-4628-8df3-43cce54d7985-pyo3-library-adoption-for-serialization-runtime-interfaces-composite-serializer-structures-utilize-combinedserializer-anyserializer
description: "PyO3 Library Adoption for Serialization Runtime Interfaces: Composite Serializer Structures Utilize Combinedserializer Anyserializer"
metadata:
  actual:
    adr_id: b16e6708-5372-4628-8df3-43cce54d7985
    status: accepted
    candidate_group_id: 683aee7d-4452-43d7-b3ee-a801b19a25b0
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/**
---

# PyO3 Library Adoption for Serialization Runtime Interfaces: Composite Serializer Structures Utilize Combinedserializer Anyserializer

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/serializers/**`

## Context

- High-throughput data serialization requires bridging low-level native data structures to dynamic runtime object representations without unnecessary intermediate allocations.
- Exporting native serializers to the foreign language runtime necessitates strict adherence to host object protocols, serialization entry points, and cyclic garbage collection mechanisms.
- Core serialization modules implement standardized contracts including to_python, to_json, and json_key alongside type-erased container structures to provide predictable serialization dispatch.
- Error handling across the language boundary requires mapping internal native serialization failures directly to host language runtime exceptions such as PyTypeError.

## Problem Statement

Native serialization engines that lack a structured binding layer risk runtime memory leaks, cyclic reference retention under host garbage collectors, and inconsistent type conversion behavior across serialization targets. A unified interface contract is required to govern how native serializer components interact with host runtime exceptions, garbage collection traversal, and object serialization entry points.

## Decision

- **R-B16E6708-001** SHOULD: Composite serializer structures SHOULD utilize CombinedSerializer and AnySerializer constructs with reference-counted shared ownership to coordinate complex multi-branch serialization pipelines.

## Policy Block

In scope:

- Native core serialization modules responsible for converting data structures into host runtime objects or JSON output.
- Type serializer implementations participating in host garbage collection and serialization dispatch.

Out of scope:

- Internal utility routines that operate purely on native primitives without crossing host runtime boundaries.
- Validation-only components that do not perform serialization or export runtime object protocols.

## Rationale

- Standardizing on PyO3 serialization contracts ensures deterministic type mapping and uniform error propagation across all native serialization pathways.
- Integrating PyGcTraverse into serializer types eliminates cyclic reference leaks when serializer instances or serialized values are retained within host runtime scopes.
- Providing distinct to_python and to_python_no_infer contracts prevents unintended type inference overhead during predictable serialization passes.
- Employing shared combined serializer structures allows composition of specialized serializers while maintaining clean boundary encapsulation.

## Consequences

Positive:

- Uniform serialization interfaces across all native data types simplify dispatch logic and maintenance.
- Native-level integration with host garbage collection prevents memory retention issues in long-running processes.
- Structured exception propagation through PyTypeError provides idiomatic error reporting to host callers.

Negative:

- Tight coupling to host runtime memory layouts and object lifecycles increases complexity in native tests.
- Implementing comprehensive serialization contracts across all specialized serializers requires additional boilerplate.

## Alternatives

- Ad-hoc manual foreign function interface wrappers without PyO3 abstractions (rejected)
  Rejected because: Manual foreign function interface bindings lack automated memory management, increase unsafe code exposure, and require manual garbage collection traversal hooks.
  When valid: Targeting standalone foreign function interface compatibility where host runtime libraries are unavailable.
- Serializing exclusively to intermediate text strings across the foreign runtime boundary (rejected)
  Rejected because: Intermediate serialization strings incur substantial memory allocation and parsing overhead compared to direct native-to-host object construction.
  When valid: Out-of-process communication architectures where shared memory or in-process runtimes cannot be used.

## Risks

- Failure to implement PyGcTraverse on composite serializers holding host object references can cause cyclic memory leaks.
  Mitigation: Enforce cyclic garbage collection traversal checks in continuous integration test harnesses for all custom serializer implementations.
  Owner: Core Engineering Team
- Mismatches between locked PyO3 dependency version and host runtime ABI can cause undefined behavior or compilation failures.
  Mitigation: Follow the mandatory lock-version grounding policy and verify runtime compatibility across supported host environments before releasing.
  Owner: Runtime Infrastructure Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When constructing new serializer definitions, implement both the direct value conversion path and the key serialization path to support dictionary key serialization requirements.
- Ensure all error branches construct PyTypeError with descriptive messages detailing the incompatible native type and expected host type.

## Continuation Context

Verify commands:

- Discover the workspace dependency manifest and execute the primary native build and test harness.
- Run the project integration test suite targeting native serialization contracts, verifying garbage collection traversal and error propagation.
- Execute repository linters and static verification checks to confirm compliance with public serialization contracts.

Accept when:

- All serializer test suites execute without errors, confirming correct output for both to_python and to_json pathways.
- Garbage collection traversal tests pass without detecting uncollected reference cycles or leaked host objects.
- Type error test assertions verify that invalid inputs consistently trigger PyTypeError at the language boundary.

## Enforcement

- Verified by: Continuous integration test suites running native serialization unit tests and host runtime integration tests.
- Verified by: Peer code review verifying adherence to PyO3 serializer contracts and garbage collection traversal implementations.
- Violation handling: Pull requests omitting required serializer contracts, PyGcTraverse implementations, or lock verification will be blocked from merging.
- Violation handling: Static analysis warnings regarding unhandled boundary exceptions must be resolved prior to release.
- Exception process: Any departure from standard PyO3 serializer contracts requires architectural review and explicit sign-off from the core runtime team.
