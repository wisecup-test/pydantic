---
version: 2
name: cross-cutting-schema-generation-handlers-interface-cal-8c91
description: "Adoption of pydantic_core as Core Schema Validation and Serialization Engine: Schema Generation Handlers Interface Callbackgetcoreschemahandler Generatejsonschemahandler"
metadata:
  actual:
    adr_id: 8c910b13-6f5e-447e-9d06-3e23e13ab70e
    status: accepted
    candidate_group_id: 0a63fccc-e005-451b-97f3-b31c7023658e
  scope:
    root: .
---

# Adoption of pydantic_core as Core Schema Validation and Serialization Engine: Schema Generation Handlers Interface Callbackgetcoreschemahandler Generatejsonschemahandler

Scope: applies to `**/*`.

These rules are ALWAYS ACTIVE for:
- Internal framework components that generate schemas, validate inputs, or serialize structured objects.
- Dataclass decorators, function call validators, and type introspection utilities requiring runtime validation.

### Rules

- **R-8C910B13-001** MUST: Schema generation handlers MUST interface with CallbackGetCoreSchemaHandler and GenerateJsonSchemaHandler to construct and resolve definition references within CoreSchema specifications.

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
