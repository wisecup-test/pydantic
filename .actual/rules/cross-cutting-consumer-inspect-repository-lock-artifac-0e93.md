---
version: 2
name: cross-cutting-consumer-inspect-repository-lock-artifac-0e93
description: "DefinitionsBuilder Module Adoption for Type Serializer Construction: Consumer Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: 0e93cf00-893f-4572-ab32-ebf08cc6eb3b
    status: accepted
    candidate_group_id: 7891ae41-65c5-48bc-9c55-39e3ad0415da
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/type_serializers/**
---

# DefinitionsBuilder Module Adoption for Type Serializer Construction: Consumer Inspect Repository Lock Artifact Determine

Scope: applies to `pydantic-core/src/serializers/type_serializers/**`.

These rules are ALWAYS ACTIVE for:
- Construction of type serializers and serializer builders within the core serialization subsystem.
- Resolution of schema definitions, recursive references, and nested type serializers.

### Rules

- **R-0E93CF00-001** MUST: The consumer MUST inspect the repository lock artifact to determine the exact resolved dependency versions before implementing or modifying serializer components.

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
