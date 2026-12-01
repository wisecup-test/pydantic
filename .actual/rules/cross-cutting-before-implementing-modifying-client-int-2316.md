---
version: 2
name: cross-cutting-before-implementing-modifying-client-int-2316
description: "External API Integration Boundary via requests: Before Implementing Modifying Client Integration Logic"
metadata:
  actual:
    adr_id: 2316510c-65a1-4021-80c7-6aa943752cea
    status: accepted
    candidate_group_id: 76cdc877-d135-4751-ac61-1e10ae45ac2a
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# External API Integration Boundary via requests: Before Implementing Modifying Client Integration Logic

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Components implementing outbound synchronous HTTP requests to external service APIs.
- External client boundary functions communicating with remote GraphQL endpoints.

### Rules

- **R-2316510C-001** MUST: Before implementing or modifying client integration logic using the HTTP client library, the consumer MUST inspect the repository lock artifact to verify the exact resolved library version against public API documentation.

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
