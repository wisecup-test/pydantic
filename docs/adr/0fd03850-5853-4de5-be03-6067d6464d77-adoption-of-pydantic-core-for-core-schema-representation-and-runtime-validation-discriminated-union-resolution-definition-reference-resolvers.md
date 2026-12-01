---
version: 2
name: 0fd03850-5853-4de5-be03-6067d6464d77-adoption-of-pydantic-core-for-core-schema-representation-and-runtime-validation-discriminated-union-resolution-definition-reference-resolvers
description: "Adoption of pydantic_core for Core Schema Representation and Runtime Validation: Discriminated Union Resolution Definition Reference Resolvers"
metadata:
  actual:
    adr_id: 0fd03850-5853-4de5-be03-6067d6464d77
    status: accepted
    candidate_group_id: 956cc0e2-2572-4be3-9fd2-9e3efe14e90c
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of pydantic_core for Core Schema Representation and Runtime Validation: Discriminated Union Resolution Definition Reference Resolvers

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic/**`

## Context

- Internal validation, serialization, and signature extraction routines require a centralized, high-performance execution runtime to enforce data integrity.
- Core schema generation and reference resolution across multiple internal subsystems depend on shared handler protocols and dictionary structures.
- Decorator adapters and function validators require uniform wrapping mechanisms that interface directly with the underlying validation core.

## Problem Statement

High-level data modeling libraries require high-throughput validation and serialization without coupling user-facing declaration syntax to low-level parsing routines. Without a standardized core schema interface and execution engine, validation logic becomes fragmented across internal decorators, serializers, and signature handlers, increasing overhead and maintenance burden.

## Decision

- **R-0FD03850-001** MUST: Discriminated union resolution and definition reference resolvers MUST raise standard lookup exceptions when referenced schema identifiers are unresolved in the schema definitions collection.

## Policy Block

In scope:

- Development and maintenance of internal schema generators, field serializers, function validators, and discriminated union resolvers.
- Integration points bridging high-level typing representations to low-level core execution schemas.

Out of scope:

- End-user public model declarations that consume generated schemas without directly interacting with internal core schema structures.
- Pure utility functions that operate strictly on primitive data types without involving validation or serialization.

Exceptions:

- **EXC-20-001** Legacy validator compatibility layers require custom wrapper signatures to bridge deprecated decorator interfaces.
  Approval: Core Architecture Maintainers
  Documentation: Document the compatibility interface mapping and bridge behavior in the module docstring.

## Rationale

- Delegating validation and serialization mechanics to pydantic_core establishes a high-performance execution foundation while keeping high-level schema generation modular and maintainable.
- Standardizing on core schema dictionaries and handler protocols enables composable schema transformations, recursive reference resolution, and uniform error reporting across complex type hierarchies.
- Separating high-level typing introspection from low-level execution boundaries allows independent evolution of user-facing declarations and core validation performance.

## Consequences

Positive:

- Provides consistent validation and serialization performance across all internal modules through centralized core primitives.
- Establishes unified handling of definition references and discriminated unions across complex schema graphs.
- Decouples type introspection logic from low-level runtime type enforcement.

Negative:

- Introduces a strict dependency boundary between high-level Python schema constructors and the low-level core schema specifications.
- Requires schema transformations to manage schema reference lookup tables and definition references explicitly to prevent resolution failures.

## Alternatives

- Implement pure Python validation and serialization routines within each internal module (rejected)
  Rejected because: A pure Python implementation lacks runtime performance parity and leads to duplicated validation logic and fragmented schema reference handling across modules.
  When valid: Prototyping standalone utility scripts where external core runtime dependencies cannot be compiled or loaded.
- Directly expose low-level core schema definitions to public consumer models without intermediate schema generation handlers (rejected)
  Rejected because: Couples user code directly to internal schema dictionaries and prevents metadata injection, type alias resolution, and decorator adaptation.
  When valid: Specialized low-level systems requiring raw performance with zero abstraction overhead.

## Risks

- Unresolved schema references during recursive schema resolution may lead to lookup failures at model build time.
  Mitigation: Enforce explicit reference checking in schema handlers and raise descriptive lookup errors for unpopulated definition references.
  Owner: Core Engineering Team
- Version drift between high-level library schema generation contracts and low-level pydantic_core schema specifications.
  Mitigation: Strictly enforce lock artifact version resolution and run automated integration suites against core schema contracts before release.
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
- Ensure that schema generation handlers propagate definition references properly into the definitions repository before resolving dependent schemas.
- Wrap internal function validators with standard metadata preservation utilities to maintain function introspection contracts.

## Continuation Context

Verify commands:

- Discover the primary build and test execution task from repository configuration and run the internal validation test suite.
- Discover the static type analysis command from workspace configuration and execute type checking across internal core bridge modules.

Accept when:

- All unit and integration tests exercising schema generation, reference resolution, and function validation pass without errors.
- Static type checking confirms all core schema handlers and callable wrappers adhere to expected protocol definitions.

## Enforcement

- Verified by: Automated continuous integration test suites executing schema generation and validation scenarios.
- Verified by: Static analysis checks verifying conformance with core handler protocols and typing definitions.
- Verified by: Peer code reviews conducted by library maintainers on all changes touching internal core utility modules.
- Violation handling: Pull requests bypassing pydantic_core schema structures or omitting reference resolution error handling will be blocked during review and continuous integration validation.
- Exception process: Exceptions for legacy compatibility wrappers must be submitted via an architecture review issue and approved by core maintainers.
