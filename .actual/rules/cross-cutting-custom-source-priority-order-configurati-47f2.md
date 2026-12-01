---
version: 2
name: cross-cutting-custom-source-priority-order-configurati-47f2
description: "Adoption of pydantic.v1 Module Architecture for Configuration Management and Function Validation: Custom Source Priority Order Configuration Ingestion"
metadata:
  actual:
    adr_id: 47f2f791-94b9-4983-90aa-c516f252cff1
    status: accepted
    candidate_group_id: e70c69e0-422a-4817-8ede-a632a7e8852d
  scope:
    root: .
    paths:
      - pydantic/v1/**
---

# Adoption of pydantic.v1 Module Architecture for Configuration Management and Function Validation: Custom Source Priority Order Configuration Ingestion

Scope: applies to `pydantic/v1/**`.

These rules are ALWAYS ACTIVE for:
- Runtime configuration models ingesting parameters from process environments, initialization keyword arguments, or secrets stores.
- Public and boundary callable functions requiring runtime type contract validation on arguments.

### Rules

- **R-47F2F791-001** MUST: Custom source priority order for configuration ingestion MUST be specified using the customise_sources class method on the configuration specification class rather than manual variable overrides.

### Verify

- Discover and run the repository test validation suites to confirm all configuration loading and decorated function executions satisfy expected schemas.
- Execute the repository static type and lint verification workflows to verify model definitions and decorator usages adhere to typing standards.

**Accept when:**

- All configuration definitions derive from BaseSettings and pass integration tests across mock environment and secret sources.
- All callable interfaces decorated with validate_arguments successfully enforce runtime parameter contracts and reject invalid inputs.
- Repository verification and test pipelines execute with zero failures or configuration warnings.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suite executions verifying configuration loading and parameter validation behavior.
- Verified by: Pull request architectural code reviews inspecting model definitions and decorator usage.
- Violation handling: Continuous integration pipeline failure upon unvalidated configuration parsing or schema violations.
- Violation handling: Rejection of pull requests introducing manual environment variable parsing or bypassing schema validation.
- Exception process: Formal review submission to the engineering architecture team detailing specific technical constraints requiring an exception.
</enforcement>
