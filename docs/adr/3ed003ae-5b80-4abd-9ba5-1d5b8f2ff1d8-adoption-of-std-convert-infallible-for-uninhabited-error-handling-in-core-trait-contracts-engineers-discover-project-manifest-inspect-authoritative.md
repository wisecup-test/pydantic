---
version: 2
name: 3ed003ae-5b80-4abd-9ba5-1d5b8f2ff1d8-adoption-of-std-convert-infallible-for-uninhabited-error-handling-in-core-trait-contracts-engineers-discover-project-manifest-inspect-authoritative
description: "Adoption of std::convert::Infallible for Uninhabited Error Handling in Core Trait Contracts: Engineers Discover Project Manifest Inspect Authoritative"
metadata:
  actual:
    adr_id: 3ed003ae-5b80-4abd-9ba5-1d5b8f2ff1d8
    status: accepted
    candidate_group_id: b56f322f-71ae-4c3c-8bec-e194f71cc70a
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of std::convert::Infallible for Uninhabited Error Handling in Core Trait Contracts: Engineers Discover Project Manifest Inspect Authoritative

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- Generic traits governing input handling, error line generation, and serialization state require associated error types across abstract contracts.
- Certain trait implementations and internal state transitions are mathematically guaranteed not to produce runtime errors.
- Ad-hoc error sentinel representations or empty unit types fail to communicate uninhabited semantics to compiler exhaustiveness analysis and foreign function interface boundaries.
- Adopting a standardized standard library uninhabited type establishes uniform semantics across input processing and serialization pipelines.

## Problem Statement

Abstract core contracts for input parsing and serialization require concrete associated error types to satisfy trait bounds, but implementations that cannot fail risk introducing spurious error branches, defensive error handling, and runtime branch overhead when using placeholder types.

## Decision

- **R-3ED003AE-001** MUST: Engineers MUST discover the project manifest and inspect the authoritative lock artifact to verify all dependency constraints and language environment baselines before implementing or altering core trait contracts.

## Policy Block

In scope:

- Abstract trait definitions requiring associated error types for input processing
- Serialization extra state and recursion guarding abstractions
- Line error conversion contracts bridging internal and external boundaries

Out of scope:

- Fallible parsing, validation, and serialization routines that can encounter runtime errors
- External foreign function interface boundaries returning dynamic runtime exception objects

## Rationale

- Using an uninhabited type provides compile-time proof that an error condition cannot occur, allowing the compiler to optimize away unreachable branches.
- Standardizing on std::convert::Infallible eliminates divergent custom sentinel error types across input processing and serialization modules.
- The evidence confirms consistent adoption of std::convert::Infallible across line error generation, serializer extra states, and abstract input contracts.
- Alignment with standard library uninhabited types prevents error conversion boilerplate in generic trait compositions.

## Consequences

Positive:

- Unreachable error paths are proven by the type system and optimized out by the compiler without runtime overhead.
- Generic trait signatures remain uniform and reusable across both fallible and infallible input adapters.
- Prevents defensive error handling and redundant fallback branches in high-throughput validation paths.

Negative:

- Requires developers to understand uninhabited type semantics when implementing generic trait contracts.
- Trait bounds must accommodate associated error types even when specific implementations never produce an error.

## Alternatives

- Using the unit type as the associated error type for infallible operations (rejected)
  Rejected because: The unit type contains a valid inhabitant value and fails to convey uninhabited semantics to compiler exhaustiveness checks, risking accidental error instantiation.
  When valid: When interacting with legacy third-party interfaces that strictly require a unit error representation.
- Declaring custom zero-variant uninhabited enums per module (rejected)
  Rejected because: Introducing redundant bespoke empty enums creates trait incompatibility and impedes code reuse across module boundaries.
  When valid: When building standalone components in environments lacking standard library definitions.

## Risks

- Developers unfamiliar with uninhabited types may attempt to handle or unwrap errors unnecessarily.
  Mitigation: Provide architectural guidelines and enforce compiler exhaustiveness matching in code review.
  Owner: Engineering Team
- Refactoring an infallible operation to a fallible one requires breaking changes to trait signatures.
  Mitigation: Ensure associated error types are decoupled from concrete call sites through generic trait parameters.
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
- When declaring associated types on generic traits where implementations cannot fail, set the associated error type directly to std::convert::Infallible.
- Ensure pattern matching on results with std::convert::Infallible errors leverages match exhaustion rather than unwrap calls to guarantee zero-cost branch elimination.

## Continuation Context

Verify commands:

- Discover the primary build and test invocation configured in the project repository and execute the full test suite.
- Discover the static analysis and type verification script in the project manifest and execute type checking across core crates.

Accept when:

- All compilation and static analysis checks pass with zero warnings regarding unreachable code or unmatched enum variants.
- All unit tests verifying infallible input traits and serializer extra state execute and pass cleanly.

## Enforcement

- Verified by: Automated continuous integration compilation and type check verification
- Verified by: Peer code review of trait definitions and associated error type assignments
- Violation handling: Pull requests introducing ad-hoc unit error types or custom uninhabited enums for infallible contracts will be blocked until refactored to std::convert::Infallible.
- Exception process: Exceptions require approval from core architecture maintainers with documented justification regarding third-party trait compatibility constraints.
