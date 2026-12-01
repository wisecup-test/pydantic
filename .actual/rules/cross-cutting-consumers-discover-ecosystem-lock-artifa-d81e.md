---
version: 2
name: cross-cutting-consumers-discover-ecosystem-lock-artifa-d81e
description: "Requests HTTP Client Library Adoption: Consumers Discover Ecosystem Lock Artifact Verify"
metadata:
  actual:
    adr_id: d81e5b0e-0029-4e88-a6d9-32d3b8993b3f
    status: accepted
    candidate_group_id: 1b72da7f-dc0e-475b-8c24-20c7f52f9f32
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Requests HTTP Client Library Adoption: Consumers Discover Ecosystem Lock Artifact Verify

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Automation scripts and standalone utilities executing outbound synchronous HTTP requests to external network endpoints.

### Rules

- **R-D81E5B0E-001** MUST: Consumers MUST discover the ecosystem lock artifact and verify the exact resolved version of the HTTP client library before implementation.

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
