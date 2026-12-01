---
version: 2
name: 09fddd57-e8a3-4782-a445-04a3449dd577-external-api-integration-boundary-via-requests-authentication-credentials-external-client-boundaries-retrieved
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/actions/people/**`

## Context

- Outbound client integrations require deterministic network transport boundaries when interacting with remote service endpoints.
- Remote GraphQL API endpoints require structured POST requests containing query strings, variable dictionaries, and operation identifiers.
- External client interactions without explicit timeout controls risk indefinite execution hangs during remote service latency or outages.

## Problem Statement

Ad-hoc external API invocations without standardized request configuration, timeout constraints, and status validation lead to brittle network boundaries and unhandled communication failures across external integrations.

## Decision

- **R-09FDDD57-001** SHOULD: Authentication credentials for external client boundaries SHOULD be retrieved via dedicated secret retrieval methods and injected through authorization headers rather than embedded in payload bodies.

## Policy Block

In scope:

- Components implementing outbound synchronous HTTP requests to external service APIs.
- External client boundary functions communicating with remote GraphQL endpoints.

Out of scope:

- Internal inter-process communication within local execution environments.
- Asynchronous streaming or message queue integrations.

Exceptions:

- **EXC-26-001** Direct local subprocess or filesystem operations where network transport is not involved.
  Approval: Architecture review board
  Documentation: Document exemption in component boundary specification.

## Rationale

- Using requests.post with explicit timeouts prevents unbounded hanging on unresponsive upstream endpoints.
- Validating HTTP status codes and checking response data structures before deserialization ensures boundary errors are identified before domain processing.
- Concentrating outbound queries within dedicated boundary functions isolates external protocol schemas from core data access routines.

## Consequences

Positive:

- Deterministic timeout constraints prevent workflow execution stalls during remote endpoint degradation.
- Standardized payload envelopes and error checking improve debuggability of external API responses.
- External integration points remain decoupled from internal data manipulation routines.

Negative:

- Synchronous requests.post invocations block thread execution during remote network latency.
- Maintaining individual request payload definitions requires continuous synchronization with external schema changes.

## Alternatives

- Direct asynchronous HTTP client adoption (rejected)
  Rejected because: Synchronous execution meets existing script execution requirements without adding event-loop complexity.
  When valid: When high-throughput concurrent outbound requests are required across service boundaries.
- Unbounded synchronous calls without explicit timeouts (rejected)
  Rejected because: Omitting timeout specifications risks hanging processes indefinitely on remote service delays.
  When valid: Never valid for network-bound interactions.

## Risks

- Remote endpoint rate limiting or downtime causing downstream process termination.
  Mitigation: Ensure error logging captures response body details and status codes for upstream diagnostics.
  Owner: Engineering Team
- Token expiration or authentication header misconfiguration leading to unauthorized response errors.
  Mitigation: Access tokens via secure secret accessor methods prior to header assembly.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Configure network timeouts on all outbound client calls using repository configuration objects rather than hardcoded values.
- Inspect response payloads for endpoint error structures even when HTTP status indicates success.

## Continuation Context

Verify commands:

- Discover and run the project repository integration test suite to verify external client network boundary behaviors.
- Execute repository static code verification linters to ensure all outbound HTTP client calls include explicit timeout parameters.

Accept when:

- All outbound HTTP invocations specify explicit timeout parameters derived from configuration.
- Response status code validation and error payload inspection precede response data processing.
- Integration verification passes without unhandled network exceptions.

## Enforcement

- Verified by: Automated static analysis checks detecting outbound HTTP calls without configured timeouts.
- Verified by: Pull request code reviews examining external client boundary implementations.
- Violation handling: Pull requests containing untimed or unvalidated outbound HTTP calls are rejected at review stage.
- Violation handling: Build failures triggered during automated quality gate inspection.
- Exception process: Submit an architecture decision request to the lead maintainer specifying technical constraints justifying alternative transport mechanisms.
