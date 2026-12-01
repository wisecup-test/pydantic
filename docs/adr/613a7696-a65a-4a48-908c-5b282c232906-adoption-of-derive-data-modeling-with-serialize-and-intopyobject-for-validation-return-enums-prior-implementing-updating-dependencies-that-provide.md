---
version: 2
name: 613a7696-a65a-4a48-908c-5b282c232906-adoption-of-derive-data-modeling-with-serialize-and-intopyobject-for-validation-return-enums-prior-implementing-updating-dependencies-that-provide
description: "Adoption of derive Data Modeling with Serialize and IntoPyObject for Validation Return Enums: Prior Implementing Updating Dependencies That Provide"
metadata:
  actual:
    adr_id: 613a7696-a65a-4a48-908c-5b282c232906
    status: accepted
    candidate_group_id: a48a107b-0711-45a9-9f46-5414193ab404
  scope:
    root: .
    paths:
      - pydantic-core/src/input/**
---

# Adoption of derive Data Modeling with Serialize and IntoPyObject for Validation Return Enums: Prior Implementing Updating Dependencies That Provide

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/input/**`

## Context

- Data modeling within the input processing layer requires return structures that represent validation outcomes across multiple operational modes such as exact, strict, and lax evaluation.
- Return enumeration types require automatic serialization capabilities and cross-runtime object representation without manual boilerplate implementation.
- Standard trait implementations including comparison and conversion traits must remain uniform across all public return variants.

## Problem Statement

Input validation return types must represent diverse outcome variants across distinct validation modes while supporting serialization and runtime object conversions. Hand-crafting serialization and conversion traits introduces maintenance overhead and structural inconsistency across return variants.

## Decision

- **R-613A7696-001** MUST: Prior to implementing or updating dependencies that provide serialization or runtime object conversion traits, the consumer MUST inspect the repository lock artifact to determine and adhere to the exact resolved dependency versions.

## Policy Block

In scope:

- Validation return enumeration data models requiring serialization or runtime object conversion.
- Constructors governing modal validation execution.

Out of scope:

- Internal scratchpad structures and non-public validation helper routines.
- Data models that do not cross runtime execution boundaries or external serialization interfaces.

Exceptions:

- **EX-29-001** A return type requires specialized serialization logic that cannot be satisfied by standard derive macro expansion.
  Approval: Core Architecture Review
  Documentation: Document custom trait implementations with architectural justification in code comments.

## Rationale

- Automating trait derivation for serialization and object transformation ensures consistent structural behavior across all return variants while eliminating manual implementation errors.
- Encapsulating variant instantiation behind distinct constructor contracts for exact, strict, and lax modes guarantees predictable validation semantics across calling code.
- Standardizing data modeling trait derivations simplifies interface stability across language runtimes and serialization targets.

## Consequences

Positive:

- Eliminates repetitive manual boilerplate for serialization and cross-runtime conversion traits.
- Guarantees compile-time enforcement of return model formatting and contract constructors.
- Standardizes validation outcome handling across distinct validation execution modes.

Negative:

- Increases compilation overhead due to procedural macro expansion across derived traits.
- Couples data model definitions to specific serialization and object conversion trait interfaces.

## Alternatives

- Manual implementation of serialization and runtime conversion traits for every return enum variant (rejected)
  Rejected because: Introduces significant boilerplate, increases maintenance burden, and creates risk of inconsistent trait behavior across variants.
  When valid: Valid only when custom low-level serialization formatting is required that macros cannot produce.
- Dynamic runtime type dispatch without compile-time derived contracts (rejected)
  Rejected because: Eliminates compile-time type safety and introduces runtime overhead during outcome evaluation.
  When valid: Valid in dynamic environments where types cannot be known or bound at build time.

## Risks

- Macro expansion changes across dependency upgrades may introduce unintended trait behavior or break compilation.
  Mitigation: Verify dependency changes against the authoritative lock artifact before upgrading and execute the project verification suites.
  Owner: Engineering Team
- Constructors for distinct validation modes may drift in contract behavior if not uniformly validated.
  Mitigation: Enforce contract constructor tests covering exact, strict, and lax return variants across all validation paths.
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
- Inspect existing data model definitions in the input validation subsystem to follow established derive conventions for return enums.
- Implement dedicated public constructors for each supported validation mode rather than exposing enum variant fields directly.

## Continuation Context

Verify commands:

- Discover and execute the repository build verification command to ensure all derive macro expansions compile without warnings or errors.
- Discover and execute the repository test suite to validate return enum behavior across exact, strict, and lax evaluation contracts.
- Discover and execute the repository static analysis and linting checks to confirm adherence to data modeling derive guidelines.

Accept when:

- All return enumeration data models compile successfully with derived serialization and runtime conversion traits.
- Automated test suites pass without regressions across all validation contract constructors.
- Static analysis reports zero policy violations regarding unapproved manual trait implementations on return models.

## Enforcement

- Verified by: Continuous integration test execution and static analysis checks.
- Verified by: Peer code review verifying trait derive patterns on new or modified data models.
- Violation handling: Automated build failure if compilation or lint checks detect non-conforming return models.
- Violation handling: Code review rejection for return types bypassing required contract constructors.
- Exception process: Submit an architectural exception request detailing why custom trait implementations are required over standard derive macros, subject to core review approval.
