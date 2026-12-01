---
version: 2
name: cross-cutting-internal-class-wrappers-dataclass-decora-1e66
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

Scope: applies to `**/*`.

These rules are ALWAYS ACTIVE for:
- Internal framework components that generate schemas, validate inputs, or serialize structured objects.
- Dataclass decorators, function call validators, and type introspection utilities requiring runtime validation.

### Rules

- **R-1E66B000-001** MUST: Internal class wrappers, dataclass decorators, and function validation utilities MUST expose and populate standard protocol attributes, including __pydantic_core_schema__, __pydantic_validator__, and __pydantic_serializer__, to interface with the core validation engine.

### Verify

- Discover and run the project test execution runner targeting schema validation and serialization suites.
- Discover and execute the project static type analysis runner across internal schema generation modules.
- Discover and execute the repository dependency validation suite to confirm lockfile integrity against core engine imports.

**Accept when:**

- All unit and integration test suites covering schema generation, validation calls, and serialization execute without errors.
- Static type checkers verify complete protocol compliance with CoreSchema, SchemaValidator, and SchemaSerializer contracts.
- All recursive and discriminated union schema resolution passes complete without missing definition errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test matrix verifying validation and serialization behavior across supported environments.
- Verified by: Static type analysis gates enforcing protocol conformance on all schema handlers.
- Verified by: Pull request architectural code reviews by core framework maintainers.
- Violation handling: Pull requests attempting ad-hoc validation loops or bypassing core schema protocols will be blocked at continuous integration review.
- Violation handling: Violations identified during code review must be refactored to consume the core engine contracts before merging.
- Exception process: Exceptions must be proposed via an architectural request to the framework maintainers detailing why core schema delegation cannot meet operational requirements.
- Exception process: Approved exceptions require explicit inline architectural rationale and approval from two core maintainers.
</enforcement>
