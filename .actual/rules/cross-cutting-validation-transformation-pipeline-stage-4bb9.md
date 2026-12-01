---
version: 2
name: cross-cutting-validation-transformation-pipeline-stage-4bb9
description: "Adoption of annotated_types for Standardized Type Constraint Metadata: Validation Transformation Pipeline Stages That Enforce"
metadata:
  actual:
    adr_id: 4bb9fbeb-8410-4237-9d01-9c017a5cefc6
    status: accepted
    candidate_group_id: 942fe9e9-02dc-4f52-9e4f-664f7ef088b2
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of annotated_types for Standardized Type Constraint Metadata: Validation Transformation Pipeline Stages That Enforce

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Model field definitions where value bounds, lengths, or predicates are declared.
- Type extensions and wrapper classes that encapsulate validation constraints.
- Functional transformation and validation pipelines that apply declarative constraints.

### Rules

- **R-4BB9FBEB-001** MUST: Validation and transformation pipeline stages that enforce bounds or conditions MUST wrap and emit standard annotated_types constraint markers.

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
