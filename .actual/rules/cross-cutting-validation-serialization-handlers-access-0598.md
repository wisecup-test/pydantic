---
version: 2
name: cross-cutting-validation-serialization-handlers-access-0598
description: "Adoption of pydantic_core Schema Contracts and Validation Protocols: Validation Serialization Handlers Access Execution Context"
metadata:
  actual:
    adr_id: 0598a2bc-5368-47f1-8b44-b43d1bbeb2c1
    status: accepted
    candidate_group_id: e57e6bbb-f5dd-4e21-a7f9-82ead8d5db96
  scope:
    root: .
---

# Adoption of pydantic_core Schema Contracts and Validation Protocols: Validation Serialization Handlers Access Execution Context

Scope: applies to `**/*`.

These rules are ALWAYS ACTIVE for:
- Validation schema definitions, serialization handlers, and schema generation modules within the repository.
- Interfaces bridging runtime data structures to the core validation engine.

### Rules

- **R-0598A2BC-001** SHOULD: Validation and serialization handlers SHOULD access execution context, field names, and operational modes exclusively through ValidationInfo and SerializationInfo protocol interfaces.

### Verify

- Discover and execute the repository type-checking test suite to verify structural conformance of schema definitions and protocols.
- Discover and execute the validation test suite to confirm that schema errors and validation errors produce expected diagnostic structures.
- Discover and execute the documentation generation scripts to ensure schema contracts and conversion tables render without errors.

**Accept when:**

- All schema definitions pass static type verification against CoreConfig and protocol definitions with zero type diagnostics.
- Validation test runs complete with all ValidationError handling and error formatting tests passing.
- Documentation generation plugins successfully extract and format schema attributes without encountering missing properties.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing static type analysis against schema and protocol declarations.
- Verified by: Mandatory code reviews verifying that all new validation interfaces adhere to established structural protocols.
- Violation handling: Build pipeline failures upon static typing diagnostics or schema protocol mismatches.
- Violation handling: Rejection of pull requests introducing untyped dictionary configurations or bypassing ValidationError structures.
- Exception process: Submit an architectural review request outlining the justification for deviating from core schema protocols.
- Exception process: Obtain written approval from the core engineering maintainers before merging transitional or non-standard configurations.
</enforcement>
