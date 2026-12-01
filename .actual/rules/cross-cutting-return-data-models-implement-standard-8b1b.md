---
version: 2
name: cross-cutting-return-data-models-implement-standard-8b1b
description: "Adoption of derive Data Modeling with Serialize and IntoPyObject for Validation Return Enums: Return Data Models Implement Standard Comparison"
metadata:
  actual:
    adr_id: 8b1b8d27-b20a-4061-a423-8cd92b64e0d7
    status: accepted
    candidate_group_id: a48a107b-0711-45a9-9f46-5414193ab404
  scope:
    root: .
    paths:
      - pydantic-core/src/input/**
---

# Adoption of derive Data Modeling with Serialize and IntoPyObject for Validation Return Enums: Return Data Models Implement Standard Comparison

Scope: applies to `pydantic-core/src/input/**`.

These rules are ALWAYS ACTIVE for:
- Validation return enumeration data models requiring serialization or runtime object conversion.
- Constructors governing modal validation execution.

### Rules

- **R-8B1B8D27-001** SHOULD: Return data models SHOULD implement standard comparison and string parsing conversion traits when representing ordered or convertible validation outputs.

### Verify

- Discover and execute the repository build verification command to ensure all derive macro expansions compile without warnings or errors.
- Discover and execute the repository test suite to validate return enum behavior across exact, strict, and lax evaluation contracts.
- Discover and execute the repository static analysis and linting checks to confirm adherence to data modeling derive guidelines.

**Accept when:**

- All return enumeration data models compile successfully with derived serialization and runtime conversion traits.
- Automated test suites pass without regressions across all validation contract constructors.
- Static analysis reports zero policy violations regarding unapproved manual trait implementations on return models.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test execution and static analysis checks.
- Verified by: Peer code review verifying trait derive patterns on new or modified data models.
- Violation handling: Automated build failure if compilation or lint checks detect non-conforming return models.
- Violation handling: Code review rejection for return types bypassing required contract constructors.
- Exception process: Submit an architectural exception request detailing why custom trait implementations are required over standard derive macros, subject to core review approval.
</enforcement>
