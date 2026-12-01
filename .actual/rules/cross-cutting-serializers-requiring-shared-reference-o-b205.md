---
version: 2
name: cross-cutting-serializers-requiring-shared-reference-o-b205
description: "DefinitionsBuilder Module Adoption for Type Serializer Construction: Serializers Requiring Shared Reference Ownership Across"
metadata:
  actual:
    adr_id: b205ff04-9252-47d1-ace2-7de6d967bf54
    status: accepted
    candidate_group_id: 7891ae41-65c5-48bc-9c55-39e3ad0415da
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/type_serializers/**
---

# DefinitionsBuilder Module Adoption for Type Serializer Construction: Serializers Requiring Shared Reference Ownership Across

Scope: applies to `pydantic-core/src/serializers/type_serializers/**`.

These rules are ALWAYS ACTIVE for:
- Construction of type serializers and serializer builders within the core serialization subsystem.
- Resolution of schema definitions, recursive references, and nested type serializers.

### Rules

- **R-B205FF04-001** SHOULD: Serializers requiring shared reference ownership across thread or execution boundaries SHOULD utilize Arc wrappers for immutable definition structures.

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
