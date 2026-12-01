---
version: 2
name: 99681b43-f2ef-414a-a2d8-04058f3a3b60-adoption-of-annotated-types-for-standardized-type-constraint-metadata-field-definition-constructs-validation-pipelines-represent
description: "Adoption of annotated_types for Standardized Type Constraint Metadata: Field Definition Constructs Validation Pipelines Represent"
metadata:
  actual:
    adr_id: 99681b43-f2ef-414a-a2d8-04058f3a3b60
    status: accepted
    candidate_group_id: 942fe9e9-02dc-4f52-9e4f-664f7ef088b2
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of annotated_types for Standardized Type Constraint Metadata: Field Definition Constructs Validation Pipelines Represent

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic/**`

## Context

- Type annotations require portable metadata representation to express value constraints without coupling schemas to internal validation machinery.
- Multiple modules within the library define field specifications, type modifiers, and transformation pipelines that evaluate value bounds and predicate conditions.
- Adopting a shared ecosystem specification enables external static analyzers and schema consumers to inspect field constraints uniformly.

## Problem Statement

Representing field constraints through bespoke internal attributes couples validation definitions to specific runtime internals, preventing cross-ecosystem metadata reuse and requiring separate constraint representations across field models, type definitions, and processing pipelines.

## Decision

- **R-99681B43-001** MUST: Field definition constructs and validation pipelines MUST represent type constraints using annotated_types metadata classes rather than custom internal constraint representations.

## Policy Block

In scope:

- Model field definitions where value bounds, lengths, or predicates are declared.
- Type extensions and wrapper classes that encapsulate validation constraints.
- Functional transformation and validation pipelines that apply declarative constraints.

Out of scope:

- Internal serialization formatting attributes that do not enforce type constraints.
- Third-party framework compatibility adaptors that require legacy metadata formats.

## Rationale

- Using annotated_types standardizes numeric, length, and predicate constraint declarations into standardized metadata objects compatible with modern type annotation standards.
- Centralizing constraint definitions prevents duplicate validation implementations across model fields, custom types, and transformation pipelines.
- Standard metadata classes enable downstream tooling to interpret validation constraints without importing internal validator execution logic.

## Consequences

Positive:

- Provides a unified, interoperable metadata model for constraints across field declarations, type definitions, and pipeline steps.
- Enables external tools and static analyzers to inspect validation rules using standardized type metadata.
- Reduces architectural duplication by reusing common constraint abstractions across multiple core subsystems.

Negative:

- Requires internal mapping layers to translate ecosystem metadata objects into core execution schemas.
- Introduces an external dependency requirement across core field and type definition modules.
- Constrains declarative attributes to the structural representations supported by the shared metadata specification.

## Alternatives

- Proprietary Internal Constraint Classes (rejected)
  Rejected because: Isolates type metadata within library-specific structures, preventing external type checkers and companion libraries from inspecting constraints.
  When valid: Valid when operating in closed runtime environments where external typing interoperability is not required.
- Bare String and Dictionary Kwarg Storage (rejected)
  Rejected because: Sacrifices static type safety, makes metadata inspection error-prone, and precludes structured constraint composition.
  When valid: Valid for legacy loosely-typed configurations without schema introspection requirements.

## Risks

- Upstream changes or version mismatches in annotated_types could cause schema generation discrepancies.
  Mitigation: Strictly enforce lock-file version grounding before runtime dependency evaluation and validate metadata mapping in test suites.
  Owner: engineering team
- Overhead of converting constructor keyword arguments into metadata objects on field definition paths.
  Mitigation: Cache metadata lookup tables and avoid redundant conversion passes during model construction.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Populate metadata lookup mappings by linking field argument names directly to their corresponding constraint classes.
- When rebuilding annotations from field definitions, bundle collected constraint objects into the reconstructed type representation.

## Continuation Context

Verify commands:

- Discover the repository test runner script and execute test suites covering field metadata extraction and pipeline constraints.
- Discover the repository type checker script and verify type compatibility of metadata lookup definitions.
- Discover the repository dependency lock verification script to confirm environment alignment with locked dependency specifications.

Accept when:

- All field definition tests verify that constraint keyword arguments are translated into annotated_types instances.
- Pipeline constraint methods successfully construct and return valid constraint objects.
- Static type verification confirms type compatibility across all metadata construction and lookup tables.

## Enforcement

- Verified by: Automated continuous integration test suites verifying constraint extraction and pipeline behavior.
- Verified by: Static type analysis validating constraint signatures and metadata inheritance.
- Verified by: Architectural code review checking that new constraint parameters adhere to standard metadata types.
- Violation handling: Pull requests introducing proprietary constraint classes where standard metadata classes exist must be updated to use annotated_types.
- Violation handling: Build failures triggered by unverified dependency versions must block merging until lock artifacts are synchronized.
- Exception process: Submit an architectural review request demonstrating that an unsupported constraint category cannot be represented via standard metadata or custom base metadata extensions.
