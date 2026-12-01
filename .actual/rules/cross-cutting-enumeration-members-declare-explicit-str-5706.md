---
version: 2
name: cross-cutting-enumeration-members-declare-explicit-str-5706
description: "Adoption of enum Module for Configuration and Protocol Specification: Enumeration Members Declare Explicit String Literal"
metadata:
  actual:
    adr_id: 5706fce2-c7c7-415f-9075-91ea148e982b
    status: accepted
    candidate_group_id: 5a6b6c39-db03-4763-b617-70a5bee5bffd
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of enum Module for Configuration and Protocol Specification: Enumeration Members Declare Explicit String Literal

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Configuration schemas, model behavior controls, and parsing protocol dispatch interfaces across core data-modeling libraries.
- Type signatures and validation pathways defining discrete, bounded option sets.

### Rules

- **R-5706FCE2-001** MUST: Enumeration members MUST declare explicit string literal values matching their identifier names to preserve serialization equivalence across system boundaries.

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
