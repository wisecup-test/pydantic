---
version: 2
name: a9a163f8-5fb3-412a-b843-86a940f05c04-adoption-of-crate-lookup-key-lookuppath-for-structured-input-key-navigation-before-implementing-updating-any-component-that
description: "Adoption of crate::lookup_key::LookupPath for Structured Input Key Navigation: Before Implementing Updating Any Component That"
metadata:
  actual:
    adr_id: a9a163f8-5fb3-412a-b843-86a940f05c04
    status: accepted
    candidate_group_id: 964ea4be-7fc7-43ed-9b91-fd79f158c67c
  scope:
    root: .
    paths:
      - pydantic-core/src/input/**
---

# Adoption of crate::lookup_key::LookupPath for Structured Input Key Navigation: Before Implementing Updating Any Component That

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/input/**`

## Context

- Multiple input representations require consistent navigation and field resolution strategies across heterogeneous data structures.
- Concrete input handlers and abstract input traits require a shared abstraction to navigate compound keys and nested paths without duplicating traversal logic.
- The internal module crate::lookup_key::LookupPath provides a centralized representation for path elements and multi-segment field lookups.
- Centralizing path navigation ensures identical error semantics and lookup semantics across all input implementations.

## Problem Statement

Handling diverse input data formats requires uniform field extraction, nested path navigation, and compound key lookup. Without a centralized lookup path abstraction, each input handler would implement disparate key extraction mechanisms, leading to semantic drift, duplicated traversal code, and inconsistent lookup behavior across data types.

## Decision

- **R-A9A163F8-001** MUST: Before implementing or updating any component that integrates with external runtime dependencies, the consumer MUST inspect the repository lock artifact to determine and verify the exact resolved version.

## Policy Block

In scope:

- Input data processing modules and input validation traits requiring key extraction or nested path traversal
- Concrete input handlers adapting specific data formats to core validation contracts

Out of scope:

- Direct scalar value conversions that do not perform field lookup or path navigation
- Top-level validator initialization routines that do not process runtime input payloads

Exceptions:

- **EXP-20-001** A primitive input representation performs single-level key equality without compound or nested path segments
  Approval: Architecture Review Board approval
  Documentation: Document the single-level key optimization and path delegation bypass in the component implementation documentation

## Rationale

- Evidence from the core input codebase demonstrates recurring integration of crate::lookup_key::LookupPath across abstract input trait contracts and concrete input handlers.
- Centralizing lookup path parsing and traversal into crate::lookup_key::LookupPath prevents redundant path evaluation logic across different input formats.
- Standardizing on a unified path contract guarantees identical path resolution semantics regardless of whether input arrives as structured strings or native data payloads.

## Consequences

Positive:

- Guarantees identical field navigation behavior and path syntax across all input formats.
- Decouples input decoding logic from complex path traversal algorithms.
- Reduces code duplication across concrete input handler implementations.

Negative:

- Introduces an internal module dependency across all input handler implementations.
- Adds abstraction indirection for simple single-segment field lookups.

## Alternatives

- Implement custom ad-hoc key traversal within each concrete input handler (rejected)
  Rejected because: Leads to code duplication, divergent path navigation behavior, and inconsistent error handling across input formats.
  When valid: Only in isolated single-format prototypes with no requirements for nested path traversal.
- Externalize path lookup to a separate third-party path evaluation library (rejected)
  Rejected because: Adds third-party dependency overhead and potential runtime impedance mismatch with core input abstractions.
  When valid: When standard external path query standards are strictly mandated across external boundaries.

## Risks

- Performance overhead from traversing complex multi-segment LookupPath structures during high-throughput validation
  Mitigation: Profile path traversal hot paths and optimize single-segment lookup representations within the LookupPath structure.
  Owner: Core Engine Team
- Tight coupling of all input abstractions to the internal LookupPath interface
  Mitigation: Maintain strict interface boundaries on crate::lookup_key::LookupPath to limit API churn across dependent modules.
  Owner: Core Engine Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Construct new input handlers by implementing the abstract input contracts and passing field resolution queries through crate::lookup_key::LookupPath.
- Ensure all derive macros applied to input structures conform to the modeling style expected by the core input module hierarchy.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and test validation suite to verify LookupPath integration across input handlers.
- Execute the repository benchmark suite to ensure LookupPath field resolution satisfies performance criteria.

Accept when:

- All input handler test suites execute and pass without path resolution regressions.
- Static contract verification confirms all field navigation calls dispatch through crate::lookup_key::LookupPath.

## Enforcement

- Verified by: Automated continuous integration checks verifying compile-time trait implementations
- Verified by: Peer code review auditing input handler path delegation
- Violation handling: Pull requests bypassing crate::lookup_key::LookupPath for nested key extraction will be blocked during review.
- Exception process: Exceptions require submission of an architectural rationale to the Core Engine Team demonstrating measurable performance benefits for specialized input representations.
