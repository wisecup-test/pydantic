---
version: 2
name: ee9768b6-cc9a-49ad-b765-3ac41ec02ca8-pyo3-string-interning-via-pyo3-intern-in-serialization-engine-serialization-routines-combine-interned-string-references
description: "PyO3 String Interning via pyo3::intern in Serialization Engine: Serialization Routines Combine Interned String References"
metadata:
  actual:
    adr_id: ee9768b6-cc9a-49ad-b765-3ac41ec02ca8
    status: accepted
    candidate_group_id: 69437550-2af5-4968-9ede-0882f7b83e72
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/**
---

# PyO3 String Interning via pyo3::intern in Serialization Engine: Serialization Routines Combine Interned String References

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/serializers/**`

## Context

- High-frequency serialization across the native-to-foreign runtime boundary frequently accesses repetitive dictionary keys, field identifiers, and schema attribute strings.
- Allocating fresh string instances on each field inspection or dictionary serialization introduces severe memory churn and execution latency across boundary crossings.
- Reusing statically known or frequently queried string identifiers through PyO3 string interning provides cached object references without repeated heap allocation.

## Problem Statement

Serializing structured data across the foreign function interface requires recurring lookups and transformations on standardized field names, dictionary keys, and schema definitions. Instantiating unmanaged or dynamically allocated string representations on every serialization traversal creates allocation bottlenecks and degrades throughput across runtime boundaries.

## Decision

- **R-EE9768B6-001** SHOULD: Serialization routines SHOULD combine interned string references with borrowed string representations or fast-hashing associative containers to minimize intermediate memory allocations during field filtering and lookup operations.

## Policy Block

In scope:

- Type serialization modules handling model fields, nullable structures, and attribute inspection
- Field and key filtering components querying recurrent schema keys or dictionary paths
- Foreign function boundary transformations involving static or repetitive string identifiers

Out of scope:

- Serialization of dynamic arbitrary payload contents with high cardinality
- Pure native internal operations that do not traverse or interact with the foreign runtime boundary

Exceptions:

- **EXC-20-001** Dynamic field keys are generated at runtime with high entropy where interning would cause memory leakage in the foreign runtime string cache
  Approval: Architectural review sign-off by serialization runtime leads
  Documentation: Document the unbounded cardinality risk and justify dynamic string allocation in the module design documentation

## Rationale

- Recurring field and attribute resolution across runtime boundaries represents a critical path in serialization performance.
- Using pyo3::intern ensures that runtime string objects corresponding to static field identifiers are constructed once and subsequently accessed by pointer reference.
- Evidence across type serializers and filtering components demonstrates consistent adoption of pyo3::intern alongside associative structures to eliminate allocation latency.

## Consequences

Positive:

- Eliminates redundant string object allocation and deallocation across foreign function boundaries during serialization.
- Accelerates dictionary key lookups and attribute matching by enabling direct pointer comparisons in the foreign runtime.
- Standardizes string identifier lifecycle management across model serializers and schema filters.

Negative:

- Retains interned string objects in foreign runtime memory for the lifetime of the process.
- Imposes strict engineering discipline to avoid interning unbounded dynamic string keys which would cause memory leaks.

## Alternatives

- Allocate fresh foreign string instances for each field access and dictionary key lookup (rejected)
  Rejected because: Incurs substantial memory allocation overhead and garbage collection pressure on high-throughput serialization workloads.
  When valid: Only viable when string identifiers have infinite cardinality and are never accessed repeatedly.
- Maintain a bespoke process-level hash map of string references in native memory (rejected)
  Rejected because: Duplicates foreign runtime interning mechanics, introduces synchronization complexity, and fails to integrate with native interpreter string caching.
  When valid: Valid when operating in a runtime-agnostic environment lacking built-in foreign string interning support.

## Risks

- Unbounded growth of foreign runtime intern tables if dynamic user-provided keys are inadvertently passed to pyo3::intern
  Mitigation: Enforce code review checks and automated static linting restricting pyo3::intern to static string literals and bounded schema identifiers
  Owner: Serialization Engineering Team
- Behavioral divergence across foreign library versions regarding interning lifecycle or thread-local storage semantics
  Mitigation: Strict lock-file version grounding and automated boundary regression suites executed across all target platforms
  Owner: Core Runtime Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Audit all field extraction routines in type serializers to ensure string constants utilized in dictionary lookups use pyo3::intern rather than ad-hoc string instantiation.
- Pair interned identifiers with zero-copy borrowed types and specialized hash collections when managing schema exclusion or inclusion sets.

## Continuation Context

Verify commands:

- Discover the repository build script or task runner from project configuration and execute the native test suite covering serialization modules.
- Discover the repository linting and static analysis configuration to verify compliance with interning usage policies across foreign function interface boundaries.
- Discover the benchmark execution harness from repository documentation and run the serialization throughput regression suite.

Accept when:

- All native test suites covering type serializers and schema filtering complete with zero failures.
- Static analysis confirms pyo3::intern is used for static schema field identifiers without dynamic string leakage.
- Serialization benchmarks demonstrate no regression in throughput or boundary allocation metrics.

## Enforcement

- Verified by: Pull request code reviews focusing on foreign function interface boundary allocations
- Verified by: Continuous integration pipeline executing automated test validation and benchmark regressions
- Verified by: Static analysis linter rules verifying restricted usage of interning primitives
- Violation handling: Pull requests introducing uninterned static strings in serialization hot paths or applying interning to dynamic values will be blocked from merging until corrected
- Exception process: Submit an architectural exception request detailing the cardinality characteristics and throughput requirements for review by serialization runtime leads
