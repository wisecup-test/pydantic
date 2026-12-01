---
version: 2
name: ef956619-13ad-4d2c-95ee-39b009805063-adopt-pyo3-for-core-validator-runtime-interoperability-validator-components-interface-runtime-dynamic-objects
description: "Adopt PyO3 for Core Validator Runtime Interoperability: Validator Components Interface Runtime Dynamic Objects"
metadata:
  actual:
    adr_id: ef956619-13ad-4d2c-95ee-39b009805063
    status: accepted
    candidate_group_id: a4d8f520-dcc7-4ad8-9ef2-c886d62918da
  scope:
    root: .
    paths:
      - pydantic-core/src/validators/**
---

# Adopt PyO3 for Core Validator Runtime Interoperability: Validator Components Interface Runtime Dynamic Objects

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/validators/**`

## Context

- High-throughput validation requires low-overhead foreign function interoperability between compiled validator modules and dynamic runtime data structures.
- Validator components need direct access to runtime dictionary mappings, interned symbols, and callable references without intermediate serialization boundaries.
- Cross-thread validator reuse demands that validator components encapsulate immutable execution logic wrapped in thread-safe reference counters.

## Problem Statement

Validation engines that bridge native and host runtime boundaries often incur severe performance penalties and memory overhead when converting dynamic data structures into intermediate representations. The validation subsystem requires an integrated library interface that provides zero-cost foreign function access to dynamic object dictionaries and interned symbols while preserving thread safety and strict typing within compiled validation routines.

## Decision

- **R-EF956619-001** MUST: Validator components MUST interface with runtime dynamic objects and mappings using PyO3 bindings rather than bespoke foreign function interface layers or intermediate serialization formats.

## Policy Block

In scope:

- Core validator structures implementing schema validation logic across host runtime boundaries.
- Foreign function boundary modules interfacing with host runtime dictionaries and callable references.

Out of scope:

- Internal native data transformations that do not cross host runtime boundaries.
- Standalone utility routines operating exclusively on primitive types without host runtime interop.

## Rationale

- Adopting PyO3 provides memory-safe foreign function bindings to host dynamic objects, eliminating serialization bottlenecks during high-frequency validation passes.
- Utilizing pyo3::types::PyDict and pyo3::intern ensures fast key extraction and minimal memory churn for structured object validation.
- Combining PyO3 bindings with std::sync::Arc guarantees that constructed validator trees remain thread-safe and reusable across concurrent execution threads.

## Consequences

Positive:

- Enables direct memory access to host runtime dictionary structures without serialization overhead.
- Minimizes symbol lookup and string allocation overhead through native interning mechanisms.
- Guarantees thread-safe validator tree sharing across concurrent execution contexts using atomic reference counting.

Negative:

- Introduces strong compile-time and runtime coupling to host runtime foreign function interface application binary interfaces.
- Requires careful lifetime and reference management across native and dynamic memory boundaries.
- Increases native binary compilation duration due to extensive binding template expansions.

## Alternatives

- Custom foreign function interface wrapper implementation (rejected)
  Rejected because: Imposes high maintenance overhead and manual pointer bookkeeping without memory safety guarantees provided by PyO3.
  When valid: Valid when building an unmanaged native library that cannot depend on higher-level foreign function bindings.
- Intermediate serialized data exchange boundary (rejected)
  Rejected because: Incurs unacceptable serialization latency and memory allocation overhead during throughput-critical validation pipelines.
  When valid: Valid in distributed environments where components operate across distinct network boundaries or isolated process spaces.

## Risks

- Changes in host runtime internal object representations across minor releases could affect foreign function interface assumptions.
  Mitigation: Pin exact library versions via repository lock artifacts and validate against host runtime compatibility matrices in automated test pipelines.
  Owner: engineering team
- Improper lifetime or reference count tracking across the native-runtime boundary could cause memory retention issues.
  Mitigation: Enforce strict use of PyO3 managed reference types and verify resource reclamation with memory profiling tools.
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
- Ensure all shared validator instances encapsulated in std::sync::Arc satisfy Send and Sync bounds for safe cross-thread execution.
- Utilize pyo3::intern for static attribute names and schema keys to eliminate repeated dictionary hashing overhead during validation passes.

## Continuation Context

Verify commands:

- Discover the workspace test execution script from repository metadata and run the comprehensive test suite to verify foreign function binding integrity.
- Discover the static analysis and linter scripts defined in repository configuration and execute them to verify compliance with native library binding rules.
- Execute the repository benchmark harness to confirm validation throughput adheres to established latency budgets.

Accept when:

- All unit and integration tests exercising validator components compile and pass without memory access violations.
- Static analysis checks confirm that dynamic object interactions adhere to PyO3 API contracts.
- Thread-safety verification confirms all shared validator structures satisfy cross-thread safety requirements.

## Enforcement

- Verified by: Continuous integration test suites executing across supported host runtime environments.
- Verified by: Peer code review validating adherence to PyO3 type abstractions and std::sync::Arc encapsulation.
- Violation handling: Pull requests introducing unmanaged foreign function interface calls or bypassing PyO3 abstractions will be rejected.
- Violation handling: Compilation or test failures in binding validation routines block branch merging.
- Exception process: Exceptions for direct lower-level runtime invocations require architecture review approval and profiling evidence demonstrating unavoidable overhead.
