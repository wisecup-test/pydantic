---
version: 2
name: b70d11f2-f673-4bd4-ad65-ceae652145d8-pyo3-library-adoption-for-native-python-runtime-interoperability-type-serializers-managing-references-python-objects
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

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- The codebase implements core validation and serialization subsystems in native code to achieve high throughput when validating and transforming data models.
- Bridging native data structures with the Python interpreter requires foreign function interface bindings, reference counting, and integration with the host runtime garbage collector.
- Direct native manipulation of interpreter objects presents hazards including memory leaks from reference cycles and throughput degradation from repeated string allocations.
- The architecture standardizes on the pyo3 library across validation and serialization pipelines to manage interpreter boundaries consistently and safely.

## Problem Statement

Executing data validation and model serialization in native extension code requires safe, high-performance interactions with the Python runtime. Manual handling of interpreter foreign function interface calls risks segmentation faults, reference counting errors, and memory leaks from cyclic structures. The architecture requires a standardized binding layer that provides safe abstractions for Python object representations, interning for string keys, and garbage collection traversal hooks.

## Decision

- **R-B70D11F2-001** MUST: Type serializers managing references to Python objects MUST implement garbage collection traversal protocols using pyo3::gc::PyVisit and handle traversal errors via pyo3::PyTraverseError to prevent memory leaks in cyclic reference graphs.

## Policy Block

In scope:

- All native modules, validators, and serializers that directly inspect, instantiate, or serialize Python runtime objects.
- Boundary layers handling conversion between native core types and interpreter dictionaries, generators, models, and nullable types.

Out of scope:

- Pure native algorithmic operations and internal data structures that do not interface with Python runtime objects.
- Independent native utility modules operating strictly on primitive types without interpreter interaction.

## Rationale

- Adopting the pyo3 library provides idiomatic, memory-safe abstractions over the Python C API, reducing memory safety bugs and undefined behavior at the native boundary.
- Utilizing pyo3::intern across serializers reduces string allocation overhead for repetitive model field names, improving serialization performance.
- Implementing cyclic garbage collection traversal via pyo3::gc::PyVisit ensures that circular references involving native serializers and Python objects are correctly collected by the interpreter.

## Consequences

Positive:

- Memory safety and automated reference management at the native-to-interpreter boundary minimize memory corruption and crashes.
- Consistent type conversions and string interning via pyo3 improve throughput across serialization and validation workloads.
- Garbage collector integration via traversal hooks prevents memory retention in complex cyclic reference graphs.

Negative:

- Tight coupling to pyo3 abstractions ties native code updates to the upstream binding library release lifecycle.
- Native compilation times increase due to macro expansion and generic type code generation in binding layers.

## Alternatives

- Direct manual binding implementation via low-level foreign function interface headers (rejected)
  Rejected because: Manual foreign function interface management introduces severe memory safety risks, unmanaged reference counting bugs, and elevated maintenance overhead.
  When valid: Valid only in minimal embedded environments where third-party binding libraries cannot be compiled.
- Dynamic runtime foreign function interface bindings (rejected)
  Rejected because: Dynamic foreign function interfaces introduce significant invocation overhead and lack compile-time type safety guarantees.
  When valid: Valid for lightweight scripting utilities where native compilation infrastructure is unavailable.

## Risks

- Breaking changes in upstream pyo3 minor or major releases affecting binding APIs
  Mitigation: Lock exact dependency versions in repository artifacts and verify compatibility against official release documentation before upgrading.
  Owner: engineering team
- Omission of garbage collector traversal in recursive or generator serializers causing memory retention
  Mitigation: Enforce code reviews and leak-detection tests for all serializers managing Python object references.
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
- Ensure native serializer structures interacting with interpreter reference graphs implement traversal traits to register child references with the host runtime.
- Apply interning to commonly accessed field names and dictionary keys during serialization pipeline initialization to minimize runtime allocations.

## Continuation Context

Verify commands:

- Discover the native build runner from repository manifests and execute the test suite covering validation and serialization.
- Discover and run the project native lint and static analysis scripts to verify adherence to binding safety constraints.

Accept when:

- Native extension bindings compile successfully against the resolved dependency version without unsafe foreign function warnings.
- All test suites for validators and serializers pass with verified garbage collection traversal and zero reference leaks.

## Enforcement

- Verified by: Automated continuous integration build checks verifying binding compilation without warnings.
- Verified by: Automated test suites covering validation and serialization across supported interpreter environments.
- Verified by: Peer code review auditing all native modules interfacing with the interpreter runtime.
- Violation handling: Pull requests introducing unmanaged native bindings that bypass pyo3 abstractions will be blocked during review.
- Violation handling: Test failures in cyclic reference collection or serialization pipelines halt release qualification.
- Exception process: Architectural exceptions require approval from core maintainers alongside documented justification and safety audits.
