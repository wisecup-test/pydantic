---
version: 2
name: dde79a55-8b99-4a3a-b29b-82afc874db21-adoption-of-pyo3-for-foreign-runtime-type-conversion-and-boundary-marshaling-before-implementing-updating-interfaces-depending-pyo3
description: "Adoption of pyo3 for Foreign Runtime Type Conversion and Boundary Marshaling: Before Implementing Updating Interfaces Depending Pyo3"
metadata:
  actual:
    adr_id: dde79a55-8b99-4a3a-b29b-82afc874db21
    status: accepted
    candidate_group_id: 7eeff079-8900-4ac8-8d93-1a68a48ddb1e
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of pyo3 for Foreign Runtime Type Conversion and Boundary Marshaling: Before Implementing Updating Interfaces Depending Pyo3

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- Native core execution engines require structured communication and data translation mechanisms to interface with higher-level host runtimes.
- Direct foreign function interface bindings without high-level conversion abstractions introduce fragile manual memory management and type casting code.
- Core modules define complex validation results and return enumeration structures that must be consumed seamlessly by foreign runtime consumers.
- Adopting a standardized binding library provides compile-time safety and declarative derivation for object conversions across runtime boundaries.

## Problem Statement

Interfacing high-performance native core logic with dynamic host environments requires translating native data structures into host-compatible representations without compromising memory safety or incurring excessive conversion overhead. Uncoordinated, ad-hoc marshalling across validation modules risks runtime errors, memory leaks, and divergent boundary interfaces.

## Decision

- **R-DDE79A55-001** MUST: Before implementing or updating interfaces depending on the pyo3 library, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version and verify that all called APIs exist in the documentation for that locked version.

## Policy Block

In scope:

- Modules responsible for boundary data exchange between native core routines and host language runtimes
- Public return enumerations and validation structures that produce host runtime objects

Out of scope:

- Pure internal validation algorithms and builder configurations that operate strictly on native memory
- Platform-independent utility and algorithmic calculations with no foreign runtime exposure

## Rationale

- Standardizing on pyo3 provides established procedural derive macros such as IntoPyObject, eliminating repetitive handwritten conversion routines across return enums.
- Utilizing pyo3::intern and pyo3::types::PyDict centralizes optimization patterns for string caching and dictionary synthesis at the language boundary.
- Consistently structuring conversions via pyo3::IntoPyObjectExt establishes uniform error handling and type safety when crossing execution contexts.

## Consequences

Positive:

- Provides type-safe and declarative conversion mechanisms across the boundary using derive macros.
- Minimizes allocation overhead through interned string caching and native dictionary bindings.
- Unifies public return contract representations across validation and input handling modules.

Negative:

- Couples boundary layer data definitions tightly to the external pyo3 library API lifecycle.
- Requires careful version grounding against the repository lock artifact as library conversion traits evolve across major releases.

## Alternatives

- Manual C-style foreign function interface bindings and raw pointer management (rejected)
  Rejected because: Manual memory allocation and untyped pointer handling increase risk of memory safety violations and cross-boundary segmentation faults
  When valid: When targeting runtime hosts where no idiomatic binding library exists
- JSON or serialized string transport across the boundary (rejected)
  Rejected because: Serialization and deserialization introduce unacceptable latency and CPU overhead for high-frequency validation calls
  When valid: When communicating out-of-process across distributed network boundaries

## Risks

- Upstream changes in the binding library's object conversion traits can break compile-time boundary contracts.
  Mitigation: Enforce strict dependency resolution from the repository lock artifact and validate API stability before updating dependencies.
  Owner: engineering team
- Leaking host runtime types deep into core validation logic could reduce native execution modularity and testability.
  Mitigation: Restrict foreign runtime imports and conversions strictly to boundary layers and input/output contracts.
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
- Apply IntoPyObject derives to all boundary return types so conversion contracts are generated uniformly by compiler macros.
- Employ interned string identifiers via pyo3::intern when populating dictionary entries or matching repeated attribute keys to avoid redundant heap allocations.

## Continuation Context

Verify commands:

- Discover the workspace dependency manifest and verify that the pyo3 dependency declaration matches the locked resolution.
- Discover and run the project compilation and test suites to verify that all IntoPyObject implementations and conversion traits compile without warnings or errors.
- Discover and run cross-boundary integration tests to ensure data marshaling between native types and host runtime objects functions correctly.

Accept when:

- All modules importing pyo3 compile successfully against the exact version resolved in the repository lock artifact.
- All public return types designated for foreign runtime exposure derive IntoPyObject and pass boundary roundtrip test cases.
- Automated test suites confirm that validation outputs marshaled through pyo3::types::PyDict and pyo3::IntoPyObjectExt match expected host schemas.

## Enforcement

- Verified by: Continuous integration automated compilation and test suites
- Verified by: Peer code review checking adherence to boundary isolation and derive usage
- Violation handling: Pull requests introducing raw foreign pointer handling or unapproved conversion patterns will be blocked from merging.
- Violation handling: Violations detected during code review must be refactored to use standard pyo3 conversion traits before approval.
- Exception process: Architectural exceptions require formal review and approval by the engineering team with documented justification for custom boundary handling.
