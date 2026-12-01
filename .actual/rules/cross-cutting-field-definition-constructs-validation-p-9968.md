---
version: 2
name: cross-cutting-field-definition-constructs-validation-p-9968
description: "Adoption of annotated_types for Standardized Type Constraint Metadata: Field Definition Constructs Validation Pipelines Represent"
metadata:
  actual:
    adr_id: 99681b43-f2ef-414a-a2d8-04058f3a3b60
    status: accepted
    candidate_group_id: 942fe9e9-02dc-4f52-9e4f-664f7ef088b2
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of annotated_types for Standardized Type Constraint Metadata: Field Definition Constructs Validation Pipelines Represent

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Model field definitions where value bounds, lengths, or predicates are declared.
- Type extensions and wrapper classes that encapsulate validation constraints.
- Functional transformation and validation pipelines that apply declarative constraints.

### Rules

- **R-99681B43-001** MUST: Field definition constructs and validation pipelines MUST represent type constraints using annotated_types metadata classes rather than custom internal constraint representations.

### Verify

- Discover the repository test runner script and execute test suites covering field metadata extraction and pipeline constraints.
- Discover the repository type checker script and verify type compatibility of metadata lookup definitions.
- Discover the repository dependency lock verification script to confirm environment alignment with locked dependency specifications.

**Accept when:**

- All field definition tests verify that constraint keyword arguments are translated into annotated_types instances.
- Pipeline constraint methods successfully construct and return valid constraint objects.
- Static type verification confirms type compatibility across all metadata construction and lookup tables.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying constraint extraction and pipeline behavior.
- Verified by: Static type analysis validating constraint signatures and metadata inheritance.
- Verified by: Architectural code review checking that new constraint parameters adhere to standard metadata types.
- Violation handling: Pull requests introducing proprietary constraint classes where standard metadata classes exist must be updated to use annotated_types.
- Violation handling: Build failures triggered by unverified dependency versions must block merging until lock artifacts are synchronized.
- Exception process: Submit an architectural review request demonstrating that an unsupported constraint category cannot be represented via standard metadata or custom base metadata extensions.
</enforcement>
