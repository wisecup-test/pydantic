---
version: 2
name: 94679e6a-fe0e-4cfa-bb66-a6b740e66ce8-adoption-of-pydantic-core-schema-contracts-and-validation-protocols-validation-failures-propagated-validationerror-exceptions-containing
description: "Adoption of pydantic_core Schema Contracts and Validation Protocols: Validation Failures Propagated Validationerror Exceptions Containing"
metadata:
  actual:
    adr_id: 94679e6a-fe0e-4cfa-bb66-a6b740e66ce8
    status: accepted
    candidate_group_id: e57e6bbb-f5dd-4e21-a7f9-82ead8d5db96
  scope:
    root: .
---

# Adoption of pydantic_core Schema Contracts and Validation Protocols: Validation Failures Propagated Validationerror Exceptions Containing

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `**` (whole repository)

## Context

- The project requires high-performance data validation and serialization interfaces capable of bridging runtime type systems and core engine representations.
- Direct coupling between high-level model definitions and lower-level validation routines introduces circular dependencies and complicates structural schema transformations.
- Defining explicit structural contracts and configuration protocols allows schemas and validators to remain decoupled while enforcing strict type boundaries across runtime interfaces.

## Problem Statement

Without a formal schema specification contract, validation and serialization configurations become fragmented across disparate model definitions, resulting in inconsistent data parsing, unclear parameter delegation, and tight runtime coupling between domain models and the underlying execution engine.

## Decision

- **R-94679E6A-001** MUST: Validation failures MUST be propagated using ValidationError exceptions containing structured error details, and optional presence values MUST use Some wrappers.

## Policy Block

In scope:

- Validation schema definitions, serialization handlers, and schema generation modules within the repository.
- Interfaces bridging runtime data structures to the core validation engine.

Out of scope:

- Standalone utility scripts that do not perform structured data validation or serialization.
- External client payload consumers that operate strictly outside the internal schema boundary.

Exceptions:

- **EXC-20-001** Legacy compatibility wrappers require untyped dictionaries during incremental migration phases.
  Approval: Architecture review board approval is required.
  Documentation: The exception must be documented alongside the migration ticket tracking protocol adoption.

## Rationale

- Utilizing pydantic_core protocols establishes rigid structural typing for schema compilation while avoiding runtime subclass dependencies.
- Standardizing context exchange through ValidationInfo and SerializationInfo ensures validators receive complete execution state without leaking implementation details.
- Centralizing configuration in CoreConfig provides a predictable, uniform schema interface that allows engine optimizations while maintaining predictable validation semantics.

## Consequences

Positive:

- Strict protocol contracts decouple schema definitions from concrete runtime models, improving modularity and reusability.
- Structured error encapsulation via ValidationError provides detailed diagnostics and consistent error reporting paths across validation boundaries.
- Static type definitions in CoreConfig allow static type checkers and IDE tooling to catch configuration errors before runtime.

Negative:

- Adopting structural protocols requires authors to learn specialized protocol contracts instead of standard object attribute access.
- Schema authoring overhead increases due to the requirement for explicit typed dictionaries and protocol compliance across all validation paths.

## Alternatives

- Direct concrete class inheritance for validation schemas (rejected)
  Rejected because: Inheritance ties schema definitions directly to concrete class hierarchies, hindering performance optimizations and preventing clean structural separation from the execution engine.
  When valid: Small applications where dynamic inheritance overhead is negligible and schema complexity is low.
- Untyped dictionary parameters for engine configuration and context (rejected)
  Rejected because: Untyped dictionaries bypass static type validation, increase runtime error rates, and obscure required schema configuration fields.
  When valid: Rapid prototyping scenarios where schemas evolve too quickly for formal protocol specifications.

## Risks

- Mismatched protocol expectations between runtime schema definitions and compiled engine expectations can lead to runtime SchemaError exceptions.
  Mitigation: Enforce automated static type checking and integration test suites on all schema contract modifications.
  Owner: Core Engineering Team
- Breaking API changes across dependency updates could invalidate CoreConfig fields or protocol property signatures.
  Mitigation: Strict lockfile adherence and automated regression validation against upstream schema definitions.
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
- Define validation schemas using CoreConfig typed dictionaries to guarantee that serialization options, string constraints, and temporal formats align with core engine capabilities.
- When writing custom validation routines, declare parameter signatures conforming to ValidationInfo protocols to ensure seamless context passing and mode inspection.

## Continuation Context

Verify commands:

- Discover and execute the repository type-checking test suite to verify structural conformance of schema definitions and protocols.
- Discover and execute the validation test suite to confirm that schema errors and validation errors produce expected diagnostic structures.
- Discover and execute the documentation generation scripts to ensure schema contracts and conversion tables render without errors.

Accept when:

- All schema definitions pass static type verification against CoreConfig and protocol definitions with zero type diagnostics.
- Validation test runs complete with all ValidationError handling and error formatting tests passing.
- Documentation generation plugins successfully extract and format schema attributes without encountering missing properties.

## Enforcement

- Verified by: Automated continuous integration checks executing static type analysis against schema and protocol declarations.
- Verified by: Mandatory code reviews verifying that all new validation interfaces adhere to established structural protocols.
- Violation handling: Build pipeline failures upon static typing diagnostics or schema protocol mismatches.
- Violation handling: Rejection of pull requests introducing untyped dictionary configurations or bypassing ValidationError structures.
- Exception process: Submit an architectural review request outlining the justification for deviating from core schema protocols.
- Exception process: Obtain written approval from the core engineering maintainers before merging transitional or non-standard configurations.
