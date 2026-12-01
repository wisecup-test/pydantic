---
version: 2
name: cross-cutting-convert-infallible-uninhabited-error-han-3d68
description: "Adoption of std::convert::Infallible for Uninhabited Error Handling in Core Trait Contracts: Error Handling Routines Bridging Foreign Function"
metadata:
  actual:
    adr_id: 3d687599-520d-4b60-89d2-76fd4dbbd2f8
    status: accepted
    candidate_group_id: b56f322f-71ae-4c3c-8bec-e194f71cc70a
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of std::convert::Infallible for Uninhabited Error Handling in Core Trait Contracts: Error Handling Routines Bridging Foreign Function

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Abstract trait definitions requiring associated error types for input processing
- Serialization extra state and recursion guarding abstractions
- Line error conversion contracts bridging internal and external boundaries

### Rules

- **R-3D687599-001** SHOULD: Error handling routines bridging foreign function interface boundaries SHOULD use exhaustive pattern matching that permits the compiler to eliminate error branches when the error associated type is std::convert::Infallible.

### Verify

- Discover the primary build and test invocation configured in the project repository and execute the full test suite.
- Discover the static analysis and type verification script in the project manifest and execute type checking across core crates.

**Accept when:**

- All compilation and static analysis checks pass with zero warnings regarding unreachable code or unmatched enum variants.
- All unit tests verifying infallible input traits and serializer extra state execute and pass cleanly.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration compilation and type check verification
- Verified by: Peer code review of trait definitions and associated error type assignments
- Violation handling: Pull requests introducing ad-hoc unit error types or custom uninhabited enums for infallible contracts will be blocked until refactored to std::convert::Infallible.
- Exception process: Exceptions require approval from core architecture maintainers with documented justification regarding third-party trait compatibility constraints.
</enforcement>
