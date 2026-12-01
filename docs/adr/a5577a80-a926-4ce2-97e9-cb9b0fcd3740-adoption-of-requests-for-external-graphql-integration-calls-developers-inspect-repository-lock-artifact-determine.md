---
version: 2
name: a5577a80-a926-4ce2-97e9-cb9b0fcd3740-adoption-of-requests-for-external-graphql-integration-calls-developers-inspect-repository-lock-artifact-determine
description: "Adoption of requests for External GraphQL Integration Calls: Developers Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: a5577a80-a926-4ce2-97e9-cb9b0fcd3740
    status: accepted
    candidate_group_id: ee916b82-cf6f-4f97-86bb-5881c30923fa
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Adoption of requests for External GraphQL Integration Calls: Developers Inspect Repository Lock Artifact Determine

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/actions/people/**`

## Context

- Automated workflows require interaction with external GraphQL endpoints to retrieve discussion, issue, and pull request metadata.
- Direct HTTP communication using requests.post with explicit query payloads is employed to communicate with the external API.
- The pattern is isolated to a single workflow automation script rather than being established across multiple modules in the repository test suite.

## Problem Statement

Workflow automation routines need a reliable mechanism to execute GraphQL queries against external services while managing timeouts and validating responses, but the absence of a standardized client or multi-file architectural convention creates ambiguity regarding repository-wide integration testing standards.

## Decision

- **R-A5577A80-001** MUST: Developers MUST inspect the repository lock artifact to determine and verify the exact resolved version of the HTTP client library before authoring integration routines.

## Policy Block

In scope:

- Scripts and automation routines executing outbound HTTP integration calls to external GraphQL endpoints.

Out of scope:

- Unit tests that mock network interfaces or internal module interaction testing.

## Rationale

- Direct requests.post invocations provide a simple mechanism for transmitting GraphQL payloads without requiring a heavyweight third-party SDK.
- Configuring explicit timeout limits and logging response error collections prevents silent failure modes during external service communication.
- Because this convention appears in only one isolated file, it is documented as a narrow integration pattern rather than a comprehensive repository-wide architectural standard.

## Consequences

Positive:

- Ensures consistent timeout handling and payload formatting across outbound GraphQL HTTP calls.
- Enables structured validation of response payloads using typed domain models.

Negative:

- Lacks centralized connection pooling or shared retry policies across different workflow scripts.
- Couples integration callers directly to specific HTTP client API signatures rather than an abstracted boundary interface.

## Alternatives

- Adopting a dedicated GraphQL client library with schema code generation (rejected)
  Rejected because: Introducing a specialized GraphQL client library introduces excessive dependency overhead for simple query dispatch within automated workflow scripts.
  When valid: When complex client-side caching or normalized store management is necessary across the primary application codebase.
- Using built-in standard library HTTP client modules without external dependencies (rejected)
  Rejected because: The standard library modules require verbose boilerplate for header construction, payload encoding, and error collection compared to requests.post.
  When valid: When zero-dependency execution is strictly required by the runtime environment.

## Risks

- Unchecked external service rate limits or transient network disruptions causing integration step failures.
  Mitigation: Implement structured error logging and consider adding exponential backoff retry policies.
  Owner: Engineering Team
- Divergence in HTTP client invocation patterns across different automation scripts due to single-file scope.
  Mitigation: Extract shared integration call helpers into a centralized internal utility module if pattern usage expands.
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
- Ensure that requests.post invocations pass query strings and variable dictionaries within the JSON body rather than URL query parameters.
- Extract credentials securely from configuration settings using dedicated secret retrieval methods before injecting into authorization headers.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the integration test suite configured in the repository.
- Locate the repository static analysis and linting scripts to verify adherence to timeout and error-handling rules.

Accept when:

- All outbound integration calls configure explicit timeouts and structured error handling.
- The project test runner and verification checks pass without failures.

## Enforcement

- Verified by: Automated continuous integration pipeline checks.
- Verified by: Peer code reviews during pull request evaluations.
- Violation handling: Pull requests containing unhandled integration calls or missing timeout parameters are flagged and blocked from merging.
- Exception process: Exceptions must be submitted via architectural review with documented justification for custom HTTP integration mechanisms.
