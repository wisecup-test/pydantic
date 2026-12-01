---
version: 2
name: cross-cutting-external-response-payloads-parsed-valida-4ef9
description: "BaseModel Protocol Schemas for External API Responses: External Response Payloads Parsed Validated Through"
metadata:
  actual:
    adr_id: 4ef9a70e-bf2e-48d2-ac00-e237db060c9a
    status: accepted
    candidate_group_id: 5ce2ca62-a628-4129-af65-b464fda599f9
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# BaseModel Protocol Schemas for External API Responses: External Response Payloads Parsed Validated Through

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- External client integrations consuming public or external GraphQL API responses.
- Workflow scripts and modules deserializing remote network payloads into structured data models.

### Rules

- **R-4EF9A70E-001** MUST: External API response payloads MUST be parsed and validated through structured schema classes inheriting from BaseModel prior to accessing domain attributes.

### Verify

- Discover the project test runner configuration and execute the integration test suite validating schema deserialization against mocked external responses.
- Discover the static type analyzer from the repository toolchain and execute type checking across all external API schema definitions.

**Accept when:**

- All external API client response parsing tests execute successfully without schema validation failures.
- Static type analysis confirms zero type errors across all BaseModel schema classes and consuming integration routines.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test execution and static type checking gates.
- Verified by: Peer code review verification ensuring all external endpoint integrations define corresponding BaseModel response schemas.
- Violation handling: Pull requests containing unvalidated dynamic dictionary access for external API responses must be blocked until schemas are defined.
- Exception process: Temporary exceptions require approval from the integration architecture team with an associated tracking ticket for schema completion.
</enforcement>
