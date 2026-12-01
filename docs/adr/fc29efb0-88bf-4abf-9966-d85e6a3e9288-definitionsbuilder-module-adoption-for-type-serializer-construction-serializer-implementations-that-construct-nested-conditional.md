---
version: 2
name: fc29efb0-88bf-4abf-9966-d85e6a3e9288-definitionsbuilder-module-adoption-for-type-serializer-construction-serializer-implementations-that-construct-nested-conditional
description: "DefinitionsBuilder Module Adoption for Type Serializer Construction: Serializer Implementations That Construct Nested Conditional"
metadata:
  actual:
    adr_id: fc29efb0-88bf-4abf-9966-d85e6a3e9288
    status: accepted
    candidate_group_id: 7891ae41-65c5-48bc-9c55-39e3ad0415da
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/type_serializers/**
---

# DefinitionsBuilder Module Adoption for Type Serializer Construction: Serializer Implementations That Construct Nested Conditional

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/serializers/type_serializers/**`

## Context

- Type serialization across structured data models requires constructing specialized serializer instances that resolve schema definitions and handle complex nested or recursive types.
- Serializer builders coordinate with the DefinitionsBuilder internal module to register and resolve reusable type definitions without circular instantiation loops.
- Interoperability with runtime data structures requires sharing state across serializer boundaries using reference-counting structures and dictionary representations.
- Without a centralized definitions builder module, each type serializer builder would duplicate schema reference lookups and definition tracking logic.

## Problem Statement

Constructing type serializers for nested and recursive data structures without a unified definition resolution mechanism leads to duplicate reference resolution logic, risk of infinite recursion during schema compilation, and inconsistent state synchronization across serializer instances.

## Decision

- **R-FC29EFB0-001** MUST: Serializer implementations that construct nested or conditional serializers MUST pass the active DefinitionsBuilder context to child serializer construction routines.

## Policy Block

In scope:

- Construction of type serializers and serializer builders within the core serialization subsystem.
- Resolution of schema definitions, recursive references, and nested type serializers.

Out of scope:

- Leaf value serializers that operate without reference lookups or nested schema definitions.
- Components outside the serializer construction lifecycle that do not resolve definition references.

Exceptions:

- **EXC-20-001** A serializer requires isolated mock definitions exclusively during unit testing of error handling paths.
  Approval: Core Subsystem Maintainers
  Documentation: Record the architectural justification in the testing module documentation.

## Rationale

- Centralizing definition resolution in DefinitionsBuilder ensures that recursive schema definitions are resolved safely and deterministically across all serializer builders.
- Standardizing on DefinitionsBuilder across type serializers prevents redundant lookup mechanisms and ensures uniform handling of shared schema dictionaries.
- Evidence from the core serialization codebase confirms consistent integration with DefinitionsBuilder alongside shared reference wrappers across multiple serializer modules.

## Consequences

Positive:

- Guarantees deterministic, safe resolution of recursive and referenced schema definitions across all serializer implementations.
- Eliminates redundant definition tracking and registry logic across distinct type serializer modules.
- Provides thread-safe access to compiled schema definitions across serializer boundaries.

Negative:

- Couples serializer builder contracts directly to the DefinitionsBuilder interface and lifecycle.
- Adds architectural indirection to straightforward serializer construction paths that do not contain nested definitions.

## Alternatives

- Ad-hoc definition resolution implemented individually within each serializer builder (rejected)
  Rejected because: Duplicates schema traversal code across multiple builders and creates vulnerability to infinite recursion on cyclic definitions.
  When valid: Only viable in minimal serialization systems lacking recursive types or shared definition references.
- Global static definition registry accessible throughout the process lifecycle (rejected)
  Rejected because: Introduces global mutable state and inhibits concurrent schema compilation across isolated execution contexts.
  When valid: Acceptable only in strictly single-threaded environments with static global schemas.

## Risks

- Modifications to the DefinitionsBuilder public contract may break multiple dependent serializer builders simultaneously.
  Mitigation: Enforce strict interface stability and validate all serializer builders in the regression test suite.
  Owner: Core Serialization Maintainers
- Improper handling of cyclical definitions could result in memory leaks or construction deadlocks.
  Mitigation: Verify cycle detection logic and track reference counts within DefinitionsBuilder lifecycle tests.
  Owner: Core Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure all new serializer builders implement the standard builder contract and accept a reference to DefinitionsBuilder during construction.
- When constructing serializers for composite types, delegate child schema compilation to DefinitionsBuilder to preserve reference resolution integrity.

## Continuation Context

Verify commands:

- Locate the repository build tool and run the complete test suite for the serialization subsystem.
- Discover and run the static analysis and linter checks to ensure compliance with architectural module constraints.
- Execute the integration test suite validating recursive and circular schema serialization definitions.

Accept when:

- All unit and integration tests for serializer builders pass without circular dependency or reference resolution errors.
- Static analysis confirms that all type serializer builders consume DefinitionsBuilder without architectural boundary violations.

## Enforcement

- Verified by: Automated continuous integration test suites and code coverage gates.
- Verified by: Architectural code review gates on all modifications to the serialization subsystem.
- Violation handling: Pull requests introducing independent definition caches or bypassing DefinitionsBuilder must be blocked and redirected to use the shared definitions builder.
- Exception process: Exceptions must be formally documented in an architectural decision exception record approved by core subsystem maintainers before code integration.
