---
version: 2
name: cross-cutting-outbound-http-response-handling-validate-e44e
description: "External API Integration Boundary via requests: Outbound Http Response Handling Validate Status"
metadata:
  actual:
    adr_id: e44e58b5-2210-43fb-96e1-916fcc1eb602
    status: accepted
    candidate_group_id: 76cdc877-d135-4751-ac61-1e10ae45ac2a
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# External API Integration Boundary via requests: Outbound Http Response Handling Validate Status

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Components implementing outbound synchronous HTTP requests to external service APIs.
- External client boundary functions communicating with remote GraphQL endpoints.

### Rules

- **R-E44E58B5-001** MUST: Outbound HTTP response handling MUST validate status code parity and verify response payloads for error objects prior to parsing domain structures.

### Verify

- Discover and run the project repository integration test suite to verify external client network boundary behaviors.
- Execute repository static code verification linters to ensure all outbound HTTP client calls include explicit timeout parameters.

**Accept when:**

- All outbound HTTP invocations specify explicit timeout parameters derived from configuration.
- Response status code validation and error payload inspection precede response data processing.
- Integration verification passes without unhandled network exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks detecting outbound HTTP calls without configured timeouts.
- Verified by: Pull request code reviews examining external client boundary implementations.
- Violation handling: Pull requests containing untimed or unvalidated outbound HTTP calls are rejected at review stage.
- Violation handling: Build failures triggered during automated quality gate inspection.
- Exception process: Submit an architecture decision request to the lead maintainer specifying technical constraints justifying alternative transport mechanisms.
</enforcement>
