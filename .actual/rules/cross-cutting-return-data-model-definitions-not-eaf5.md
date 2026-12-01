---
version: 2
name: cross-cutting-return-data-model-definitions-not-eaf5
description: "Adoption of derive Data Modeling with Serialize and IntoPyObject for Validation Return Enums: Return Data Model Definitions Not Bypass"
metadata:
  actual:
    adr_id: eaf50432-339e-49dc-8929-b1301469279a
    status: accepted
    candidate_group_id: a48a107b-0711-45a9-9f46-5414193ab404
  scope:
    root: .
    paths:
      - pydantic-core/src/input/**
---

# Adoption of derive Data Modeling with Serialize and IntoPyObject for Validation Return Enums: Return Data Model Definitions Not Bypass

Scope: applies to `pydantic-core/src/input/**`.

These rules are ALWAYS ACTIVE for:
- Validation return enumeration data models requiring serialization or runtime object conversion.
- Constructors governing modal validation execution.

### Rules

- **R-EAF50432-001** MUST_NOT: Return data model definitions MUST NOT bypass macro trait derivation in favor of manual trait implementations unless custom serialization behavior is explicitly required and documented.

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
