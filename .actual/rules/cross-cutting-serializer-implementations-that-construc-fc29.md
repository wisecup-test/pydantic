---
version: 2
name: cross-cutting-serializer-implementations-that-construc-fc29
description: "DefinitionsBuilder Module Adoption for Type Serializer Construction: Serializer Implementations That Construct Nested Conditional"
metadata:
  actual:
    adr_id: fc29efb0-88bf-4abf-9966-d85e6a3e9288
    status: accepted
    candidate_group_id: 7891ae41-65c5-48bc-9c55-39e3ad0415da
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/type_serializers/**
---

# DefinitionsBuilder Module Adoption for Type Serializer Construction: Serializer Implementations That Construct Nested Conditional

Scope: applies to `pydantic-core/src/serializers/type_serializers/**`.

These rules are ALWAYS ACTIVE for:
- Construction of type serializers and serializer builders within the core serialization subsystem.
- Resolution of schema definitions, recursive references, and nested type serializers.

### Rules

- **R-FC29EFB0-001** MUST: Serializer implementations that construct nested or conditional serializers MUST pass the active DefinitionsBuilder context to child serializer construction routines.

### Verify

- Locate the repository build tool and run the complete test suite for the serialization subsystem.
- Discover and run the static analysis and linter checks to ensure compliance with architectural module constraints.
- Execute the integration test suite validating recursive and circular schema serialization definitions.

**Accept when:**

- All unit and integration tests for serializer builders pass without circular dependency or reference resolution errors.
- Static analysis confirms that all type serializer builders consume DefinitionsBuilder without architectural boundary violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites and code coverage gates.
- Verified by: Architectural code review gates on all modifications to the serialization subsystem.
- Violation handling: Pull requests introducing independent definition caches or bypassing DefinitionsBuilder must be blocked and redirected to use the shared definitions builder.
- Exception process: Exceptions must be formally documented in an architectural decision exception record approved by core subsystem maintainers before code integration.
</enforcement>
