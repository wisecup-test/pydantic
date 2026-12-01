---
version: 2
name: cross-cutting-components-not-execute-blocking-synchron-030f
description: "Requests HTTP Client Library Adoption: Components Not Execute Blocking Synchronous Requests"
metadata:
  actual:
    adr_id: 030f07e7-a715-43df-9434-53b32d5f82d4
    status: accepted
    candidate_group_id: 1b72da7f-dc0e-475b-8c24-20c7f52f9f32
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Requests HTTP Client Library Adoption: Components Not Execute Blocking Synchronous Requests

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Automation scripts and standalone utilities executing outbound synchronous HTTP requests to external network endpoints.

### Rules

- **R-030F07E7-001** MUST_NOT: Components MUST NOT execute blocking synchronous requests calls within performance-critical asynchronous runtime loops.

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
