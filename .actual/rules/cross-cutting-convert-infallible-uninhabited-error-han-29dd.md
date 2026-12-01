---
version: 2
name: cross-cutting-convert-infallible-uninhabited-error-han-29dd
description: "Adoption of std::convert::Infallible for Uninhabited Error Handling in Core Trait Contracts: Implementations Infallible Conversion Traits Abstract Input"
metadata:
  actual:
    adr_id: 29dd3590-cbc6-4723-ab91-95d377ab37a0
    status: accepted
    candidate_group_id: b56f322f-71ae-4c3c-8bec-e194f71cc70a
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of std::convert::Infallible for Uninhabited Error Handling in Core Trait Contracts: Implementations Infallible Conversion Traits Abstract Input

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Abstract trait definitions requiring associated error types for input processing
- Serialization extra state and recursion guarding abstractions
- Line error conversion contracts bridging internal and external boundaries

### Rules

- **R-29DD3590-001** MUST_NOT: Implementations of infallible conversion traits and abstract input handlers MUST NOT define custom empty structs, unit types, or placeholder enums to represent impossible error states.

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
