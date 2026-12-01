---
version: 2
name: cross-cutting-outbound-integration-requests-specify-ex-9831
description: "Adoption of requests for External GraphQL Integration Calls: Outbound Integration Requests Specify Explicit Request"
metadata:
  actual:
    adr_id: 983147d3-b45e-4f16-9122-e59f36bc7b64
    status: accepted
    candidate_group_id: ee916b82-cf6f-4f97-86bb-5881c30923fa
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Adoption of requests for External GraphQL Integration Calls: Outbound Integration Requests Specify Explicit Request

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Scripts and automation routines executing outbound HTTP integration calls to external GraphQL endpoints.

### Rules

- **R-983147D3-001** MUST: All outbound integration requests MUST specify an explicit request timeout parameter on requests.post to avoid unbounded blocking.

### Verify

- Discover the project test runner and execute the integration test suite configured in the repository.
- Locate the repository static analysis and linting scripts to verify adherence to timeout and error-handling rules.

**Accept when:**

- All outbound integration calls configure explicit timeouts and structured error handling.
- The project test runner and verification checks pass without failures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline checks.
- Verified by: Peer code reviews during pull request evaluations.
- Violation handling: Pull requests containing unhandled integration calls or missing timeout parameters are flagged and blocked from merging.
- Exception process: Exceptions must be submitted via architectural review with documented justification for custom HTTP integration mechanisms.
</enforcement>
