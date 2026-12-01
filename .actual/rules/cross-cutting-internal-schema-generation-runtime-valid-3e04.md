---
version: 2
name: cross-cutting-internal-schema-generation-runtime-valid-3e04
description: "Adoption of pydantic_core for Core Schema Representation and Runtime Validation: Internal Schema Generation Runtime Validation Components"
metadata:
  actual:
    adr_id: 3e0427d1-cefb-4ce4-ac75-2233105e579c
    status: accepted
    candidate_group_id: 956cc0e2-2572-4be3-9fd2-9e3efe14e90c
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of pydantic_core for Core Schema Representation and Runtime Validation: Internal Schema Generation Runtime Validation Components

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Development and maintenance of internal schema generators, field serializers, function validators, and discriminated union resolvers.
- Integration points bridging high-level typing representations to low-level core execution schemas.

### Rules

- **R-3E0427D1-001** MUST: Internal schema generation and runtime validation components MUST delegate type validation, serialization primitives, and schema representations to pydantic_core core schema definitions.

### Verify

- Discover the primary build and test execution task from repository configuration and run the internal validation test suite.
- Discover the static type analysis command from workspace configuration and execute type checking across internal core bridge modules.

**Accept when:**

- All unit and integration tests exercising schema generation, reference resolution, and function validation pass without errors.
- Static type checking confirms all core schema handlers and callable wrappers adhere to expected protocol definitions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing schema generation and validation scenarios.
- Verified by: Static analysis checks verifying conformance with core handler protocols and typing definitions.
- Verified by: Peer code reviews conducted by library maintainers on all changes touching internal core utility modules.
- Violation handling: Pull requests bypassing pydantic_core schema structures or omitting reference resolution error handling will be blocked during review and continuous integration validation.
- Exception process: Exceptions for legacy compatibility wrappers must be submitted via an architecture review issue and approved by core maintainers.
</enforcement>
