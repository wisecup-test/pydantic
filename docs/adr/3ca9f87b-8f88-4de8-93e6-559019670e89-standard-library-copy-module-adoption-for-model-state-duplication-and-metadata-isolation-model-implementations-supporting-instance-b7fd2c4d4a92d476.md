---
version: 2
name: 3ca9f87b-8f88-4de8-93e6-559019670e89-standard-library-copy-module-adoption-for-model-state-duplication-and-metadata-isolation-model-implementations-supporting-instance-b7fd2c4d4a92d476
description: "Standard Library copy Module Adoption for Model State Duplication and Metadata Isolation: Model Implementations Supporting Instance Duplication Implement"
metadata:
  actual:
    adr_id: 3ca9f87b-8f88-4de8-93e6-559019670e89
    status: accepted
    candidate_group_id: 05f2d0d7-47f9-4c65-8200-1dd14b0e3935
  scope:
    root: .
    paths:
      - pydantic/**
---

# Standard Library copy Module Adoption for Model State Duplication and Metadata Isolation: Model Implementations Supporting Instance Duplication Implement

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic/**`

## Context

- Data models, field specifications, and decorator configurations frequently share reusable type annotations and default settings across multiple class definitions.
- Direct assignment of mutable state dictionaries causes configuration leaks and cross-contamination when annotations or defaults are updated during model construction.
- Standardizing on the standard library copy module provides consistent shallow and deep state replication without introducing external runtime dependencies.

## Problem Statement

Shared mutable structures in class hierarchies, decorator proxies, and field annotations lead to unintended side effects when configurations are modified in place during schema construction and instance lifecycle operations. Without explicit cloning protocols, modifying field settings or instance attributes alters shared definitions across unrelated models, causing data corruption and nondeterministic behavior.

## Decision

- **R-3CA9F87B-001** MUST: Model implementations supporting instance duplication MUST implement __copy__ and __deepcopy__ protocols to explicitly manage state reproduction through shallow and deep copies of internal state dictionaries and field tracking sets.

## Policy Block

In scope:

- Model class definitions, root models, dataclass transformations, and schema generation modules requiring object cloning or mutation isolation.
- Decorator binding proxies and field extraction routines handling reusable metadata annotations.

Out of scope:

- Read-only primitive schema generation workflows where metadata is strictly immutable and never altered after inspection.
- Stateless functional validators that do not retain or clone instance state dictionaries.

Exceptions:

- **EXC-20-001** Performance-critical serialization pipelines where benchmarked throughput demonstrates that copying creates an unacceptable bottleneck and referenced objects are strictly immutable.
  Approval: Architecture Review Board
  Documentation: Document immutable reference guarantee and profile benchmarks in architectural documentation.

## Rationale

- The standard library copy module provides built-in __copy__ and __deepcopy__ hooks that integrate seamlessly with runtime object state dictionaries.
- Evidence across nine internal modules shows consistent usage of copy and deepcopy to isolate field definitions, decorator metadata, and root model instances.
- Explicit copying prevents cross-contamination of metadata across inheritance hierarchies while maintaining zero external dependency overhead.

## Consequences

Positive:

- Guarantees complete isolation of field metadata and model instance state across inheritance trees and concurrent operations.
- Eliminates side effects caused by in-place mutation of shared type annotations and default configuration mappings.
- Maintains zero external dependency footprint by utilizing native standard library copying capabilities.

Negative:

- Deep copying complex nested structures introduces execution latency and additional memory allocations during model construction.
- Improper handling of circular references in custom __deepcopy__ implementations requires explicit memo dictionary coordination.

## Alternatives

- Immutable data structures via custom frozen wrapper classes (rejected)
  Rejected because: Imposes severe performance overhead and developer friction across dynamic model construction workflows.
  When valid: Valid when designing purely functional data pipelines without runtime schema mutation requirements.
- Serialization-based round-trip reconstruction for state duplication (rejected)
  Rejected because: Incurs substantial serialization and validation overhead compared to direct state copying.
  When valid: Valid when transferring model state across process boundaries or persistence layers.

## Risks

- Unbounded recursion or duplicate object construction during deepcopy operations with circular references.
  Mitigation: Ensure custom __deepcopy__ methods accept and propagate the memoization dictionary to all recursive copy invocations.
  Owner: Core Architecture Team
- Performance degradation when duplicating models containing extensive nested structures.
  Mitigation: Profile copy operations and utilize selective shallow copy for immutable field subsets where complete tree recursion is unnecessary.
  Owner: Performance Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When overriding __copy__ and __deepcopy__ on model structures, ensure attribute dictionaries and tracking sets are copied individually to maintain instance independence.
- When binding decorators to classes, duplicate decorator metadata via shallow copy to prevent state accumulation across class inheritance chains.

## Continuation Context

Verify commands:

- Find and execute the repository test runner targeting model copy and deepcopy unit suites to verify state isolation.
- Locate and run static analysis linters across the codebase to ensure no direct mutation of shared metadata dictionaries occurs without prior copy invocations.

Accept when:

- All unit tests verifying model instance duplication, shallow copy, and deepcopy protocols pass without errors.
- Field configuration isolation tests confirm that mutating derived field metadata does not alter source type annotations.
- Decorator binding tests verify that decorator metadata instances are cloned per class attachment.

## Enforcement

- Verified by: Automated continuous integration test suites executing model duplication and metadata cloning validation suites.
- Verified by: Peer code review verification ensuring all new metadata transformations and model copy methods use copy or deepcopy.
- Violation handling: Pull requests mutating shared metadata without explicit copy invocation will be rejected during automated testing or code review.
- Violation handling: Detected state leakage defects will be flagged as blocking issues requiring remediation before merging.
- Exception process: Submit an architecture review request detailing the performance rationale and proving immutability guarantees for the uncopied data structure.
