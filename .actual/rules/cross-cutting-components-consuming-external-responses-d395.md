---
version: 2
name: cross-cutting-components-consuming-external-responses-d395
description: "BaseModel Protocol Schemas for External API Responses: Components Consuming External Responses Not Perform"
metadata:
  actual:
    adr_id: d3953f05-17b3-44d8-bf85-bc7b91fa68bc
    status: accepted
    candidate_group_id: 5ce2ca62-a628-4129-af65-b464fda599f9
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# BaseModel Protocol Schemas for External API Responses: Components Consuming External Responses Not Perform

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- External client integrations consuming public or external GraphQL API responses.
- Workflow scripts and modules deserializing remote network payloads into structured data models.

### Rules

- **R-D3953F05-001** MUST_NOT: Components consuming external API responses MUST_NOT perform direct dynamic dictionary indexing on raw response bodies.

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
