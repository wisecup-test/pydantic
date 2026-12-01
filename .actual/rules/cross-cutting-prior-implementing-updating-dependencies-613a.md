---
version: 2
name: cross-cutting-prior-implementing-updating-dependencies-613a
description: "Adoption of derive Data Modeling with Serialize and IntoPyObject for Validation Return Enums: Prior Implementing Updating Dependencies That Provide"
metadata:
  actual:
    adr_id: 613a7696-a65a-4a48-908c-5b282c232906
    status: accepted
    candidate_group_id: a48a107b-0711-45a9-9f46-5414193ab404
  scope:
    root: .
    paths:
      - pydantic-core/src/input/**
---

# Adoption of derive Data Modeling with Serialize and IntoPyObject for Validation Return Enums: Prior Implementing Updating Dependencies That Provide

Scope: applies to `pydantic-core/src/input/**`.

These rules are ALWAYS ACTIVE for:
- Validation return enumeration data models requiring serialization or runtime object conversion.
- Constructors governing modal validation execution.

### Rules

- **R-613A7696-001** MUST: Prior to implementing or updating dependencies that provide serialization or runtime object conversion traits, the consumer MUST inspect the repository lock artifact to determine and adhere to the exact resolved dependency versions.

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
