---
version: 2
name: cross-cutting-internal-subsystems-not-bypass-schemaval-af21
description: "Adoption of pydantic_core as Core Schema Validation and Serialization Engine: Internal Subsystems Not Bypass Schemavalidator Schemaserializer"
metadata:
  actual:
    adr_id: af219de7-c6a0-44c8-9c71-e653d2e1d30e
    status: accepted
    candidate_group_id: 0a63fccc-e005-451b-97f3-b31c7023658e
  scope:
    root: .
---

# Adoption of pydantic_core as Core Schema Validation and Serialization Engine: Internal Subsystems Not Bypass Schemavalidator Schemaserializer

Scope: applies to `**/*`.

These rules are ALWAYS ACTIVE for:
- Internal framework components that generate schemas, validate inputs, or serialize structured objects.
- Dataclass decorators, function call validators, and type introspection utilities requiring runtime validation.

### Rules

- **R-AF219DE7-001** MUST_NOT: Internal subsystems MUST NOT bypass SchemaValidator or SchemaSerializer to execute ad-hoc field parsing or serialization routines outside the core schema boundary.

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
