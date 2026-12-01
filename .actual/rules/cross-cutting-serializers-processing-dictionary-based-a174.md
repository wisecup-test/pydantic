---
version: 2
name: cross-cutting-serializers-processing-dictionary-based-a174
description: "DefinitionsBuilder Module Adoption for Type Serializer Construction: Serializers Processing Dictionary Based Configuration Runtime"
metadata:
  actual:
    adr_id: a174b926-68d6-4ce9-8f04-e7f20d0b2715
    status: accepted
    candidate_group_id: 7891ae41-65c5-48bc-9c55-39e3ad0415da
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/type_serializers/**
---

# DefinitionsBuilder Module Adoption for Type Serializer Construction: Serializers Processing Dictionary Based Configuration Runtime

Scope: applies to `pydantic-core/src/serializers/type_serializers/**`.

These rules are ALWAYS ACTIVE for:
- Construction of type serializers and serializer builders within the core serialization subsystem.
- Resolution of schema definitions, recursive references, and nested type serializers.

### Rules

- **R-A174B926-001** SHOULD: Serializers processing dictionary-based configuration or runtime values SHOULD utilize PyDict mapping interfaces for runtime interop.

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
