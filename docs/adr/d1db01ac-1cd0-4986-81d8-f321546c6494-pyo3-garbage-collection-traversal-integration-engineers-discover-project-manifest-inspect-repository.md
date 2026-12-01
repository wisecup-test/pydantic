---
version: 2
name: d1db01ac-1cd0-4986-81d8-f321546c6494-pyo3-garbage-collection-traversal-integration-engineers-discover-project-manifest-inspect-repository
description: "PyO3 Garbage Collection Traversal Integration: Engineers Discover Project Manifest Inspect Repository"
metadata:
  actual:
    adr_id: d1db01ac-1cd0-4986-81d8-f321546c6494
    status: accepted
    candidate_group_id: 5a669ad4-5e2b-4a09-9015-38a8b961e8be
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# PyO3 Garbage Collection Traversal Integration: Engineers Discover Project Manifest Inspect Repository

Date: 2025-02-23
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- Rust native extension modules interoperate directly with the foreign runtime object model to provide high-performance serialization and type processing.
- Types instantiated within the native extension layer that hold foreign object references risk participating in unmanaged cyclic references if isolated from the foreign runtime cyclic garbage collector.
- The native extension architecture adopts PyO3 traversal types to register reference-holding structures with foreign runtime garbage collection passes.

## Problem Statement

When native extension structures retain foreign runtime references across serialization builders and operational routines, circular references can escape standard reference counting. Without explicit garbage collection traversal integration via PyO3, unreferenced native structures and their associated foreign runtime objects cause memory leaks that degrade runtime stability.

## Decision

- **R-D1DB01AC-001** MUST: Engineers MUST discover the project manifest and inspect the repository lock artifact to verify the exact resolved version of PyO3 prior to implementing native bindings.

## Policy Block

In scope:

- Native extension structures, serializers, and builder types holding references to foreign runtime objects.
- Core utility functions and type serializers exposing public contracts across the native boundary.

Out of scope:

- Pure native data structures that store no foreign runtime references or heap-allocated foreign objects.
- Primitive scalar operations that do not retain state across native-foreign boundary calls.

Exceptions:

- **EX-20-001** Native structures hold strictly leaf-level immutable foreign objects that cannot form reference cycles.
  Approval: Native extension architecture review
  Documentation: Document in the struct docstring why reference cycles are impossible for the contained foreign references.

## Rationale

- Adopting PyO3 traversal types PyVisit and PyTraverseError enables the foreign cyclic garbage collector to track and reclaim heap allocations spanning the native boundary.
- Consistent integration prevents silent memory accumulation in long-running processes executing repetitive serialization workloads.
- Standardizing on PyO3 garbage collection interfaces across serializers and core utility structures ensures predictable memory reclamation across all native modules.

## Consequences

Positive:

- Eliminates memory leaks originating from cross-language cyclic references between native structures and foreign objects.
- Maintains memory safety and predictable process footprint under sustained serialization throughput.
- Provides uniform traversal error handling across all native serialization builders.

Negative:

- Imposes overhead of implementing and maintaining traversal visitor logic on every reference-holding native structure.
- Increases maintenance complexity when modifying internal field layouts of native serializers.
- Requires careful audit of field ownership to ensure all nested foreign references are visited during garbage collection passes.

## Alternatives

- Relying exclusively on reference counting without garbage collection traversal (rejected)
  Rejected because: Reference counting alone fails to detect and collect circular reference graphs containing foreign runtime objects, leading to unbounded memory leaks in persistent processes.
  When valid: Only valid for native extensions that never store foreign runtime object handles or operate exclusively on stateless primitives.
- Manual foreign runtime object deallocation hooks (rejected)
  Rejected because: Manual memory reclamation across foreign runtime boundaries is error-prone, violates foreign runtime garbage collection invariants, and risks segmentation faults or use-after-free conditions.
  When valid: Never valid when foreign runtime memory management governs object lifetimes.

## Risks

- Omission of a nested foreign reference in a PyVisit visitor implementation creates an uncollectable cycle.
  Mitigation: Enforce automated memory leak detection and cyclic garbage collection stress tests in continuous integration suites.
  Owner: engineering team
- Traversal error handling with PyTraverseError might mask underlying runtime faults if improperly propagated.
  Mitigation: Require strict error propagation without catch-and-ignore patterns across all traversal callbacks.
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
- Inspect native struct fields for foreign object references and implement the PyVisit visitor function by delegating to visit on each foreign reference.
- Ensure traversal routines return the result of the visitor callback, translating failures into PyTraverseError.

## Continuation Context

Verify commands:

- Discover the native extension build and test orchestration scripts in the repository and execute the full test suite.
- Discover the static analysis and linter configuration files in the project workspace and execute the verification checks.
- Discover and run the cyclic garbage collection validation tests defined in the repository verification suite.

Accept when:

- All native test suites pass with zero memory leaks detected during cyclic garbage collection passes.
- Static analysis checks verify that all native types holding foreign references register valid traversal visitor implementations.
- All traversal visitor implementations propagate PyTraverseError without unhandled panics.

## Enforcement

- Verified by: Automated continuous integration test runs executing cyclic garbage collection stress suites.
- Verified by: Peer code review auditing all newly added native structs holding foreign references for traversal implementation.
- Violation handling: Merge requests introducing native structures that retain foreign references without traversal implementations are blocked.
- Violation handling: Identified leaks or unvisited foreign references trigger high-priority corrective maintenance.
- Exception process: Exceptions must be submitted via architecture review with formal proof of cycle impossibility.
- Exception process: Approved exceptions must be explicitly documented within the native struct documentation block.
