---
version: 2
name: cross-cutting-components-interacting-data-validation-s-c67a
description: "Adoption of pydantic_core Schema Contracts and Validation Protocols: Components Interacting Data Validation Serialization Define"
metadata:
  actual:
    adr_id: c67ad1d1-bd11-474a-b6c6-24fd1cc394b7
    status: accepted
    candidate_group_id: e57e6bbb-f5dd-4e21-a7f9-82ead8d5db96
  scope:
    root: .
---

# Adoption of pydantic_core Schema Contracts and Validation Protocols: Components Interacting Data Validation Serialization Define

Scope: applies to `**/*`.

These rules are ALWAYS ACTIVE for:
- Validation schema definitions, serialization handlers, and schema generation modules within the repository.
- Interfaces bridging runtime data structures to the core validation engine.

### Rules

- **R-C67AD1D1-001** MUST: Components interacting with data validation and serialization MUST define schema contracts through pydantic_core structural protocols rather than concrete model implementations.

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
