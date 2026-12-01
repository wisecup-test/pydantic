---
version: 2
name: cross-cutting-applications-use-requests-library-when-c079
description: "Requests HTTP Client Library Adoption: Applications Use Requests Library When Executing"
metadata:
  actual:
    adr_id: c0795e6f-f55f-453e-9819-ff359788ca67
    status: accepted
    candidate_group_id: 1b72da7f-dc0e-475b-8c24-20c7f52f9f32
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Requests HTTP Client Library Adoption: Applications Use Requests Library When Executing

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Automation scripts and standalone utilities executing outbound synchronous HTTP requests to external network endpoints.

### Rules

- **R-C0795E6F-001** MUST: Applications MUST use the requests library when executing synchronous HTTP client requests for outbound remote API communication.

### Verify

- Discover and run the repository static analysis and test validation suites against HTTP client integrations.
- Inspect outbound HTTP call sites to confirm that timeout arguments and expected response handling are present.

**Accept when:**

- The project test suite passes with all HTTP client interactions verified or mocked.
- All outbound HTTP invocations provide explicit timeout settings and handle non-successful response codes.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline checks
- Verified by: Peer code review verification of outbound network integrations
- Violation handling: Pull requests containing unconfigured HTTP calls or missing timeout parameters are rejected until rectified.
- Exception process: Submit an architectural review request outlining the justification for alternative client mechanisms or timeout exemptions.
</enforcement>
