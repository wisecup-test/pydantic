---
version: 2
name: cross-cutting-outbound-http-calls-external-endpoints-2198
description: "External API Integration Boundary via requests: Outbound Http Calls External Endpoints Executed"
metadata:
  actual:
    adr_id: 2198c9ff-dbdb-4e46-95d8-ce2aa39b8449
    status: accepted
    candidate_group_id: 76cdc877-d135-4751-ac61-1e10ae45ac2a
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# External API Integration Boundary via requests: Outbound Http Calls External Endpoints Executed

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Components implementing outbound synchronous HTTP requests to external service APIs.
- External client boundary functions communicating with remote GraphQL endpoints.

### Rules

- **R-2198C9FF-001** MUST: All outbound HTTP calls to external API endpoints MUST be executed through requests.post with explicitly declared request timeouts and structured JSON payload variables.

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
