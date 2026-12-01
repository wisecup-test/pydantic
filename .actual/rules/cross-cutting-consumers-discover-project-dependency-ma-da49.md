---
version: 2
name: cross-cutting-consumers-discover-project-dependency-ma-da49
description: "Adoption of enum Module for Configuration and Protocol Specification: Consumers Discover Project Dependency Manifest Authoritative"
metadata:
  actual:
    adr_id: da49a316-dbc0-40d4-9183-2f7a56375957
    status: accepted
    candidate_group_id: 5a6b6c39-db03-4763-b617-70a5bee5bffd
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of enum Module for Configuration and Protocol Specification: Consumers Discover Project Dependency Manifest Authoritative

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Configuration schemas, model behavior controls, and parsing protocol dispatch interfaces across core data-modeling libraries.
- Type signatures and validation pathways defining discrete, bounded option sets.

### Rules

- **R-DA49A316-001** MUST: Consumers MUST discover the project dependency manifest and authoritative lock artifact to verify the runtime environment baseline prior to implementing or modifying enumeration types.

### Verify

- Discover and run the project static type checker to verify that all enumeration usages conform to declared types without unsafe string assignments.
- Discover and execute the project automated test suite to confirm that configuration options and protocol serialization handle enumeration members as expected.

**Accept when:**

- Static type verification passes across all modules defining or consuming enumeration types with zero type errors.
- All test suites validating configuration parsing, model behavior, and protocol serialization pass without regression.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing static type analysis and test suites.
- Verified by: Mandatory peer code reviews checking adherence to string enumeration standards for new configuration options.
- Violation handling: Pull requests introducing raw unconstrained strings for bounded configuration options will fail review and must be refactored into enumerations.
- Violation handling: Automated static analysis failures blocking merge until type annotations are properly aligned.
- Exception process: Submit an architectural exception request detailing why a dynamic string or external protocol prevents enumeration adoption, subject to lead engineer sign-off.
</enforcement>
