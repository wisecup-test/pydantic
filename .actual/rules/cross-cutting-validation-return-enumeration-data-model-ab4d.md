---
version: 2
name: cross-cutting-validation-return-enumeration-data-model-ab4d
description: "Adoption of derive Data Modeling with Serialize and IntoPyObject for Validation Return Enums: Validation Return Enumeration Data Models Derive"
metadata:
  actual:
    adr_id: ab4df936-224e-42bb-bd6e-8a148e46345e
    status: accepted
    candidate_group_id: a48a107b-0711-45a9-9f46-5414193ab404
  scope:
    root: .
    paths:
      - pydantic-core/src/input/**
---

# Adoption of derive Data Modeling with Serialize and IntoPyObject for Validation Return Enums: Validation Return Enumeration Data Models Derive

Scope: applies to `pydantic-core/src/input/**`.

These rules are ALWAYS ACTIVE for:
- Validation return enumeration data models requiring serialization or runtime object conversion.
- Constructors governing modal validation execution.

### Rules

- **R-AB4DF936-001** MUST: Validation return enumeration data models MUST derive traits for Debug, Clone, Serialize, and IntoPyObject to guarantee structural uniformity across data serialization and runtime boundaries.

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
