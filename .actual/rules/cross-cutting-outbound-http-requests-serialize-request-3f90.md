---
version: 2
name: cross-cutting-outbound-http-requests-serialize-request-3f90
description: "Requests HTTP Client Library Adoption: Outbound Http Requests Serialize Request Payloads"
metadata:
  actual:
    adr_id: 3f909037-23c8-491c-9840-0aa319121033
    status: accepted
    candidate_group_id: 1b72da7f-dc0e-475b-8c24-20c7f52f9f32
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Requests HTTP Client Library Adoption: Outbound Http Requests Serialize Request Payloads

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Automation scripts and standalone utilities executing outbound synchronous HTTP requests to external network endpoints.

### Rules

- **R-3F909037-001** MUST: Outbound HTTP requests MUST serialize request payloads as structured JSON objects and define necessary request headers.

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
