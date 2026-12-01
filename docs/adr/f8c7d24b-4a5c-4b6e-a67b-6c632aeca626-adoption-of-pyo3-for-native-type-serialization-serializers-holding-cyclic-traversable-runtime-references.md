---
version: 2
name: f8c7d24b-4a5c-4b6e-a67b-6c632aeca626-adoption-of-pyo3-for-native-type-serialization-serializers-holding-cyclic-traversable-runtime-references
description: "Adoption of pyo3 for Native Type Serialization: Serializers Holding Cyclic Traversable Runtime References"
metadata:
  actual:
    adr_id: f8c7d24b-4a5c-4b6e-a67b-6c632aeca626
    status: accepted
    candidate_group_id: 848dccc7-0ba3-4199-9cb4-5db0767f584c
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/type_serializers/**
---

# Adoption of pyo3 for Native Type Serialization: Serializers Holding Cyclic Traversable Runtime References

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/serializers/type_serializers/**`

## Context

- Native serialization modules require a consistent, high-performance mechanism to construct, convert, and inspect host runtime data objects.
- Direct integration with the host interpreter runtime necessitates explicit memory safety, garbage collection awareness, and symbol interning to avoid performance degradation.
- Multiple serialization components independently adopted pyo3 interfaces alongside standard shared reference primitives to bridge native serialization and host runtime representations.

## Problem Statement

Native serialization components must communicate with host runtime objects without introducing redundant memory allocations, unsafe foreign-function bindings, or breaking interpreter garbage collection cycles.

## Decision

- **R-F8C7D24B-001** MUST: Serializers holding cyclic or traversable runtime references MUST integrate with pyo3::gc::PyVisit and propagate pyo3::PyTraverseError during garbage collector visits.

## Policy Block

In scope:

- Native type serialization implementations requiring communication with the host interpreter runtime.
- Modules defining type serializers, field builders, and schema definitions that exchange structured data with host runtime objects.

Out of scope:

- Pure native data operations and internal utilities that do not cross the boundary to the host interpreter runtime.
- Independent native algorithms that execute without requiring host garbage collector traversal or runtime object interning.

## Rationale

- Adopting pyo3 provides structured, type-safe abstractions over low-level interpreter C-API pointers, reducing the risk of memory corruption and reference counting errors.
- Standardizing on pyo3::intern and pyo3::pybacked::PyBackedStr reduces memory overhead by ensuring field names and static keys are interned rather than repeatedly cloned.
- Integrating pyo3::gc::PyVisit and pyo3::PyTraverseError ensures that complex and recursive serialization structures participate correctly in interpreter garbage collection passes without leaking memory.

## Consequences

Positive:

- Type-safe foreign function interface contracts between native serialization logic and host interpreter objects.
- Optimized allocation overhead through string interning and zero-copy or copy-on-write sharing patterns.
- Guaranteed garbage collector visibility for composite and recursive serialization structures, preventing reference cycles and memory leaks.

Negative:

- Direct compile-time and runtime coupling to the host interpreter ABI and the specific pyo3 dependency contract.
- Increased cognitive load when managing ownership semantics between native reference types and interpreter-managed handles.

## Alternatives

- Direct manual binding to host C-API raw pointers (rejected)
  Rejected because: Manual pointer manipulation introduces severe memory safety risks, unverified reference counting, and high maintenance overhead across serialization types.
  When valid: Valid only in ultra-minimal bindings where avoiding any third-party dependency wrapper is an absolute constraint.
- Serializing data entirely through intermediate serialized byte formats across an isolated process boundary (rejected)
  Rejected because: Inter-process communication and intermediate byte copying introduce significant latency and computational overhead compared to in-process memory-shared bindings.
  When valid: Valid when complete process isolation or independent execution sandboxing is required.

## Risks

- Changes in host interpreter ABI or pyo3 interface contracts during dependency updates can break serialization bindings.
  Mitigation: Verify locked dependency specifications against official upstream documentation before upgrading and enforce automated build verification.
  Owner: Engineering Team
- Improper handling of visitor traversal protocols could cause garbage collection deadlocks or memory leaks.
  Mitigation: Enforce strict code review and testing across all serializers managing cyclic or nested structures to verify visitor protocol compliance.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Consult the project dependency manifest to locate the pyo3 declaration and inspect the corresponding repository lock artifact to identify the authoritative version prior to implementing new serializer bindings.
- Ensure serializers interacting with recursive or generator objects implement traversal visitor methods to permit host garbage collection inspection.

## Continuation Context

Verify commands:

- Discover the project build and test runner from the repository configuration and run the test suite covering serialization modules.
- Discover the static analysis and linter configuration from the repository and execute verification across native serialization source files.

Accept when:

- All serialization test suites pass without memory access violations or reference counting panics.
- Static analysis checks pass with zero unresolved warnings or interface mismatches.

## Enforcement

- Verified by: Automated continuous integration pipelines executing build, test, and static verification suites.
- Verified by: Peer code review validating correct usage of pyo3 conversion and garbage collection visitor interfaces.
- Violation handling: Build or pull request rejection upon compilation failure, static analysis error, or test regression.
- Violation handling: Mandatory remediation of improper raw pointer usage or missing garbage collection visitor implementations before merging.
- Exception process: Exceptions for performance-critical micro-optimizations bypassing standard abstractions require technical lead review and documented benchmark justification.
