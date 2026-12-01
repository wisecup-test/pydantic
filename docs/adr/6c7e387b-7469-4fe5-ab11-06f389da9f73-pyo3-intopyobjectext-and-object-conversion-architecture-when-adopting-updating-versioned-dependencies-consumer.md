---
version: 2
name: 6c7e387b-7469-4fe5-ab11-06f389da9f73-pyo3-intopyobjectext-and-object-conversion-architecture-when-adopting-updating-versioned-dependencies-consumer
description: "PyO3 IntoPyObjectExt and Object Conversion Architecture: When Adopting Updating Versioned Dependencies Consumer"
metadata:
  actual:
    adr_id: 6c7e387b-7469-4fe5-ab11-06f389da9f73
    status: accepted
    candidate_group_id: 3c3586a4-fd50-419c-8634-033a2bc08aaa
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# PyO3 IntoPyObjectExt and Object Conversion Architecture: When Adopting Updating Versioned Dependencies Consumer

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- Core validation, serialization, and input translation layers require seamless interoperability between high-performance native routines and Python runtime objects.
- Manual management of Python object references and C-Python FFI primitives is prone to memory leaks, use-after-free vulnerabilities, and boilerplate divergence across modules.
- Static analysis reveals pervasive adoption of PyO3 extension traits and string interning across core validators, serializers, and input processors to standardize object transitions.

## Problem Statement

High-throughput validation and serialization engines require safe, zero-cost, and consistent data marshaling across native language and Python runtime boundaries without incurring manual memory management defects or redundant object allocations.

## Decision

- **R-6C7E387B-001** MUST: When adopting or updating versioned dependencies, the consumer MUST inspect the repository lock artifact to determine and adhere to the exact resolved dependency version before implementation.

## Policy Block

In scope:

- All native modules implementing validators, serializers, and input parsers that interact directly with Python runtime structures.
- All boundary types requiring conversion from native data representations into Python objects.

Out of scope:

- Internal native utility logic operating entirely isolated from Python runtime bindings and interpreter contexts.
- Third-party serialization routines that do not materialize Python runtime structures.

## Rationale

- Uniform adoption of pyo3::IntoPyObjectExt standardizes conversion signatures across heterogeneous data types and serializers.
- Static string interning via pyo3::intern drastically reduces garbage collector pressure and dictionary lookup latency in hot path operations.
- Standardizing on high-level PyO3 abstractions maintains compile-time verification of reference lifetimes across boundary layers.

## Consequences

Positive:

- Consistent and idiomatic conversion patterns between native data representations and Python runtime objects via pyo3::IntoPyObjectExt.
- Elimination of redundant string allocation overhead across frequent attribute and type checks via pyo3::intern.
- Compile-time memory safety and reference counting enforcement at the language boundary without manual C-Python runtime pointer tracking.

Negative:

- Tight coupling of core validation and serialization logic to PyO3 API structures and conversion trait behaviors.
- Upgrade friction when breaking changes occur in upstream PyO3 release cycles requiring systematic updates across all conversion modules.
- Increased native compilation times due to extensive trait monomorphization across serializer and validator boundaries.

## Alternatives

- Direct Foreign Function Interface (FFI) bindings via raw C-Python API primitives (rejected)
  Rejected because: Bypasses native type safety guarantees, introduces high risk of memory leaks or reference counting errors, and increases boilerplate maintenance.
  When valid: Valid only when interacting with minimal embedding environments where third-party runtime binding libraries cannot be linked.
- Generic intermediate serialization through intermediate JSON strings or byte buffers (rejected)
  Rejected because: Introduces prohibitive runtime serialization overhead and redundant allocations during high-frequency validation and serialization passes.
  When valid: Valid when decoupling heterogeneous processes communicating over standard IPC boundaries without direct memory sharing.

## Risks

- Breaking changes in upstream PyO3 minor or major releases may alter conversion trait signatures across numerous core files.
  Mitigation: Establish comprehensive regression test suites covering boundary conversion edges and verify locked upstream versions against changelogs prior to dependency upgrades.
  Owner: engineering team
- Improper application of interning on dynamic or high-cardinality string values could increase interpreter memory retention.
  Mitigation: Enforce profiling benchmarks in continuous integration pipelines to identify unintended object cloning or interning overhead.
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
- Ensure that string constants subjected to frequent matching or dictionary key generation utilize pyo3::intern to capitalize on Python internal string pooling.
- When managing shared data across serializer workers or validators, favor immutable sharing abstractions before attempting runtime cloning.

## Continuation Context

Verify commands:

- Discover the workspace build and test runner scripts from the repository configuration to execute all unit and integration test suites.
- Discover and run the static analysis and linter verification commands configured in the repository to validate foreign function interface types and trait implementations.
- Discover and execute the type-checking and compilation verification target defined in the build configuration to ensure interface conformity across native boundaries.

Accept when:

- All unit and integration tests covering native-to-Python type conversion pass without memory safety or runtime errors.
- Static analysis checks confirm all conversions adhere to pyo3::IntoPyObjectExt and pyo3::intern usage rules without reported linter warnings.
- Workspace compilation verifies that all module boundaries satisfy type safety contracts without unresolved symbol or trait errors.

## Enforcement

- Verified by: Automated continuous integration build checks verifying compilation and test pass rates across all target architectures.
- Verified by: Pull request reviews by core maintainers verifying adherence to PyO3 conversion conventions.
- Verified by: Automated linter and static verification routines configured in the project pipeline.
- Violation handling: Pull requests introducing raw pointer conversions or non-standard FFI bindings without approval will be blocked during automated verification.
- Violation handling: Violations discovered in active modules must be refactored to use standard PyO3 conversion traits before release merging.
- Exception process: Exceptions require architectural review and sign-off by the systems engineering team documented in an architecture decision addendum.
- Exception process: Any bypassed conversion trait must include concrete profiling data demonstrating why standard conversion mechanisms are insufficient.
