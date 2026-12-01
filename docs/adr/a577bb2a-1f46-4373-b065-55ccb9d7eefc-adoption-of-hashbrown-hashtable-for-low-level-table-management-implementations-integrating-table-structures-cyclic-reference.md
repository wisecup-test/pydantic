---
version: 2
name: a577bb2a-1f46-4373-b065-55ccb9d7eefc-adoption-of-hashbrown-hashtable-for-low-level-table-management-implementations-integrating-table-structures-cyclic-reference
description: "Adoption of hashbrown::HashTable for Low-Level Table Management: Implementations Integrating Table Structures Cyclic Reference"
metadata:
  actual:
    adr_id: a577bb2a-1f46-4373-b065-55ccb9d7eefc
    status: accepted
    candidate_group_id: 529ea82f-e9d6-43aa-a872-0f08935f4014
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of hashbrown::HashTable for Low-Level Table Management: Implementations Integrating Table Structures Cyclic Reference

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- Internal engine modules require high-performance, low-level table operations for state management and cyclic garbage collection traversal.
- Standard higher-level mapping structures encapsulate table internals, preventing custom visitor hooks and explicit entry allocation control.
- Adoption of hashbrown::HashTable provides direct control over table layout and raw bucket manipulation while integrating with runtime traversal contracts.

## Problem Statement

High-level associative map collections encapsulate internal table layouts, preventing specialized memory visitation, customized entry allocation, and low-overhead traversal required by native runtime garbage collection interfaces.

## Decision

- **R-A577BB2A-001** MUST: Implementations integrating table structures with cyclic reference tracking MUST propagate PyVisit visitor callbacks and handle PyTraverseError outcomes cleanly across table entries.

## Policy Block

In scope:

- Internal modules managing low-level table structures, cyclic reference tracking, and garbage collection traversal contracts.

Out of scope:

- High-level public domain models where standard collection abstractions suffice without direct bucket manipulation.

## Rationale

- The evidence across core modules demonstrates direct usage of hashbrown::HashTable for specialized table storage and traversal operations.
- Using raw table primitives avoids extraneous allocations and enables interoperability with cyclic garbage collection visitation interfaces.
- Centralizing low-level table operations on an audited library reduces defect rates compared to bespoke memory tracking implementations.

## Consequences

Positive:

- Enables deterministic memory control and zero-overhead iteration during cyclic garbage collection visits.
- Avoids redundant hashing and secondary allocations in performance-critical path operations.
- Maintains clean integration with external language runtime visitor and traversal protocols.

Negative:

- Requires explicit manual bucket and hash handling compared to high-level map interfaces.
- Elevates cognitive load during maintenance to ensure table invariants remain valid across traversal cycles.

## Alternatives

- Standard library default hash map collections (rejected)
  Rejected because: Standard map abstractions do not expose raw table layout manipulation or custom entry hashing hooks necessary for direct garbage collection traversal.
  When valid: General-purpose key-value storage where allocation overhead and cycle traversal are not performance bottlenecks.
- Custom bespoke C-compatible hash table implementations (rejected)
  Rejected because: Introduces unnecessary unsafe memory handling and maintenance burden compared to audited low-level primitives.
  When valid: Environments where no external library dependencies can be integrated into the build compilation unit.

## Risks

- Improper raw table manipulation may cause memory corruption or invalidated bucket references during resizing operations.
  Mitigation: Enforce strict module encapsulation and unit tests verifying bucket boundaries and traversal correctness under capacity expansion.
  Owner: Core Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When implementing table iteration alongside garbage collection visitor protocols, ensure bucket traversal handles visit callbacks before mutating bucket contents.
- Encapsulate raw table access behind safe public contracts to prevent exposing bucket-level manipulation across module boundaries.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution configuration from the project repository and execute test passes for core collection modules.
- Discover the static verification commands from the project manifest and execute type checking and linting across native modules.

Accept when:

- Automated test execution suites run and pass without memory corruption or segmentation faults during table lookup and garbage collection traversal.
- Static verification workflows pass with zero unresolved symbols or unhandled table traversal errors.

## Enforcement

- Verified by: Continuous integration static analysis passes and compilation verification workflows.
- Verified by: Automated test suites exercising table lookups and garbage collection traversal paths.
- Verified by: Peer code review verifying adherence to raw table constraints and safety invariants.
- Violation handling: Automated pull request checks fail if prohibited high-level collections replace raw table invariants in designated core modules.
- Violation handling: Code review blocks merges containing unreviewed data structure substitutions in garbage collection routines.
- Exception process: Submit an architectural change request detailing memory profiles and structural justification when alternative data structures are required.
- Exception process: Obtain approval from module maintainers before introducing alternative hashing collections in core paths.
