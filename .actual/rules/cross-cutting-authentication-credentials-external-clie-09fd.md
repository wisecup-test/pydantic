---
version: 2
name: cross-cutting-authentication-credentials-external-clie-09fd
description: "External API Integration Boundary via requests: Authentication Credentials External Client Boundaries Retrieved"
metadata:
  actual:
    adr_id: 09fddd57-e8a3-4782-a445-04a3449dd577
    status: accepted
    candidate_group_id: 76cdc877-d135-4751-ac61-1e10ae45ac2a
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# External API Integration Boundary via requests: Authentication Credentials External Client Boundaries Retrieved

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Components implementing outbound synchronous HTTP requests to external service APIs.
- External client boundary functions communicating with remote GraphQL endpoints.

### Rules

- **R-09FDDD57-001** SHOULD: Authentication credentials for external client boundaries SHOULD be retrieved via dedicated secret retrieval methods and injected through authorization headers rather than embedded in payload bodies.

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
