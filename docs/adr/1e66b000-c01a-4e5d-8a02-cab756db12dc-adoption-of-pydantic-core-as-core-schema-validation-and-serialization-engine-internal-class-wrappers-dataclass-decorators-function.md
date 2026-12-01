---
version: 2
name: 1e66b000-c01a-4e5d-8a02-cab756db12dc-adoption-of-pydantic-core-as-core-schema-validation-and-serialization-engine-internal-class-wrappers-dataclass-decorators-function
description: "Adoption of pydantic_core as Core Schema Validation and Serialization Engine: Internal Class Wrappers Dataclass Decorators Function"
metadata:
  actual:
    adr_id: 1e66b000-c01a-4e5d-8a02-cab756db12dc
    status: accepted
    candidate_group_id: 0a63fccc-e005-451b-97f3-b31c7023658e
  scope:
    root: .
---

# Adoption of pydantic_core as Core Schema Validation and Serialization Engine: Internal Class Wrappers Dataclass Decorators Function

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `**` (whole repository)

## Context

- Data validation and serialization require isolating execution logic into a dedicated core engine while maintaining a declarative type interface in the primary framework.
- Internal modules across function validation, dataclasses, serializers, and schema builders consistently import and interact with pydantic_core interfaces.
- Decoupling schema specification from execution mechanics ensures consistent error handling, aliasing rules, and serialization behavior across diverse object types.

## Problem Statement

Managing data validation and serialization entirely within high-level model definitions leads to scattered validation algorithms, duplicated parsing routines, and runtime performance bottlenecks. The architecture requires a standardized core schema specification and execution engine that governs validation, error formatting, and data serialization across models, dataclasses, and function call boundaries without burdening declarative class definitions with execution mechanics.

## Decision

- **R-1E66B000-001** MUST: Internal class wrappers, dataclass decorators, and function validation utilities MUST expose and populate standard protocol attributes, including __pydantic_core_schema__, __pydantic_validator__, and __pydantic_serializer__, to interface with the core validation engine.

## Policy Block

In scope:

- Internal framework components that generate schemas, validate inputs, or serialize structured objects.
- Dataclass decorators, function call validators, and type introspection utilities requiring runtime validation.

Out of scope:

- Documentation generators and documentation plugins that inspect type strings without building validation schemas.
- External client migration wrappers that emit deprecation notices without executing schema validation.

Exceptions:

- **EXC-20-001** A module performs purely static documentation generation or migration messaging where importing execution validators would introduce unnecessary runtime overhead.
  Approval: Framework Architecture Team
  Documentation: Document the bypass in the module header explaining the static-only requirement.

## Rationale

- Static evidence across internal validation utilities, dataclass builders, and signature processors shows consistent consumption of CoreSchema, SchemaValidator, and SchemaSerializer contracts.
- Delegating low-level validation routines to pydantic_core concentrates performance-critical parsing algorithms into a dedicated engine while keeping high-level declarative APIs decoupled from execution internals.
- Standardizing schema references through CallbackGetCoreSchemaHandler and GenerateJsonSchemaHandler provides deterministic reference unwrapping and recursive definition handling across complex data types.

## Consequences

Positive:

- Centralizes validation and serialization semantics in a dedicated core engine, ensuring uniform behavior across models, dataclasses, and function call validators.
- Provides strict typing contracts through CoreSchema, CoreConfig, ValidationInfo, and SerializationInfo protocols.
- Enables optimized data parsing while allowing the high-level framework layer to focus on declarative user interfaces and type modeling.

Negative:

- Introduces tight architectural coupling to the core schema interface, requiring coordinated changes across package boundaries when core contracts evolve.
- Increases cognitive overhead for internal maintainers who must manage reference resolution, schema definitions, and handler overrides.

## Alternatives

- Implement all validation and serialization algorithms directly within high-level Python class methods (rejected)
  Rejected because: In-line Python validation loops scatter parsing logic across model definitions, degrade runtime performance, and prevent shared execution logic across models, dataclasses, and function signatures.
  When valid: In lightweight frameworks with minimal validation complexity and no requirement for high-throughput serialization.
- Rely solely on standard library dataclass fields and inspect module introspection without an intermediary schema protocol (rejected)
  Rejected because: Standard library introspection does not provide rich error contexts, customizable aliasing rules, or serialized representation mappings required for complex data structures.
  When valid: When building zero-dependency utilities that only need basic attribute assignment without validation constraints.

## Risks

- Schema definitions may drift from the core engine contract if dependency lock synchronization is neglected during workspace updates.
  Mitigation: Enforce automated test pipelines and strict lockfile validation checks during continuous integration runs.
  Owner: Core Framework Engineering Team
- Circular schema definitions or recursive type references can trigger lookup failures during schema resolution if definition references are unhandled.
  Mitigation: Utilize CallbackGetCoreSchemaHandler and definition reference tracking to ensure all recursive references resolve cleanly.
  Owner: Core Framework Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When constructing CoreSchema definitions, ensure that definition references are registered with unique reference keys before invoking schema generation on recursive structures.
- Ensure all class decorators populating PydanticDataclass or equivalent protocols explicitly assign SchemaValidator and SchemaSerializer instances upon class construction completion.

## Continuation Context

Verify commands:

- Discover and run the project test execution runner targeting schema validation and serialization suites.
- Discover and execute the project static type analysis runner across internal schema generation modules.
- Discover and execute the repository dependency validation suite to confirm lockfile integrity against core engine imports.

Accept when:

- All unit and integration test suites covering schema generation, validation calls, and serialization execute without errors.
- Static type checkers verify complete protocol compliance with CoreSchema, SchemaValidator, and SchemaSerializer contracts.
- All recursive and discriminated union schema resolution passes complete without missing definition errors.

## Enforcement

- Verified by: Continuous integration test matrix verifying validation and serialization behavior across supported environments.
- Verified by: Static type analysis gates enforcing protocol conformance on all schema handlers.
- Verified by: Pull request architectural code reviews by core framework maintainers.
- Violation handling: Pull requests attempting ad-hoc validation loops or bypassing core schema protocols will be blocked at continuous integration review.
- Violation handling: Violations identified during code review must be refactored to consume the core engine contracts before merging.
- Exception process: Exceptions must be proposed via an architectural request to the framework maintainers detailing why core schema delegation cannot meet operational requirements.
- Exception process: Approved exceptions require explicit inline architectural rationale and approval from two core maintainers.
