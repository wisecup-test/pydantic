---
version: 2
name: cross-cutting-schema-generation-workflows-construct-re-b606
description: "Adoption of pydantic_core for Core Schema Representation and Runtime Validation: Schema Generation Workflows Construct Resolve Definitions"
metadata:
  actual:
    adr_id: b606bdde-9bbf-4e65-96d3-fca32041d440
    status: accepted
    candidate_group_id: 956cc0e2-2572-4be3-9fd2-9e3efe14e90c
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of pydantic_core for Core Schema Representation and Runtime Validation: Schema Generation Workflows Construct Resolve Definitions

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Development and maintenance of internal schema generators, field serializers, function validators, and discriminated union resolvers.
- Integration points bridging high-level typing representations to low-level core execution schemas.

### Rules

- **R-B606BDDE-001** MUST: Schema generation workflows MUST construct and resolve schema definitions using standard core schema handlers and reference dictionaries containing definition references.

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
