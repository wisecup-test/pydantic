---
version: 2
name: cross-cutting-http-requests-executed-via-post-1857
description: "Requests HTTP Client Library Adoption: Http Requests Executed Via Post Configure"
metadata:
  actual:
    adr_id: 1857ef50-2149-4dea-a96f-90a4004e3688
    status: accepted
    candidate_group_id: 1b72da7f-dc0e-475b-8c24-20c7f52f9f32
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Requests HTTP Client Library Adoption: Http Requests Executed Via Post Configure

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Automation scripts and standalone utilities executing outbound synchronous HTTP requests to external network endpoints.

### Rules

- **R-1857EF50-001** MUST: HTTP requests executed via requests.post MUST configure explicit timeout thresholds on every remote call to prevent indefinite socket blocking.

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
