---
version: 2
name: d81e5b0e-0029-4e88-a6d9-32d3b8993b3f-requests-http-client-library-adoption-consumers-discover-ecosystem-lock-artifact-verify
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/actions/people/**`

## Context

- The codebase requires outbound network communication to fetch remote data and interact with external web APIs.
- An isolated automation script utilizes the requests library to dispatch HTTP POST queries with configured timeouts and JSON payloads.
- The pattern is currently restricted to single-file scope without repository-wide adoption evidence.

## Problem Statement

Outbound network communication requires a consistent HTTP client approach with enforced timeouts and payload serialization, avoiding unconfigured sockets and uncontrolled external dependencies across isolated scripts.

## Decision

- **R-D81E5B0E-001** MUST: Consumers MUST discover the ecosystem lock artifact and verify the exact resolved version of the HTTP client library before implementation.

## Policy Block

In scope:

- Automation scripts and standalone utilities executing outbound synchronous HTTP requests to external network endpoints.

Out of scope:

- High-throughput asynchronous services requiring non-blocking concurrent event loops.
- Internal inter-process communication within the local operating system boundary.

Exceptions:

- **EXC-20-001** A dedicated non-blocking asynchronous client is required for high-concurrency event loops.
  Approval: Architecture Review Board
  Documentation: Record the client exception and concurrency benchmarks in the project decision log.

## Rationale

- The requests library provides an established, synchronous interface for issuing HTTP requests with concise payload configuration.
- Enforcing explicit timeout values on requests calls prevents process hanging when remote endpoints experience degradation.
- Evidence demonstrates localized usage of requests.post with timeout parameters, though cross-project adoption remains unconfirmed.

## Consequences

Positive:

- Synchronous outbound HTTP operations remain predictable and straightforward to implement.
- Explicit timeout configurations protect automation tasks from indefinite network blocking.
- Standardized JSON serialization minimizes manual payload formatting boilerplate.

Negative:

- Synchronous HTTP calls block execution threads during network round trips.
- Adopting the library in isolated scripts without shared abstraction risks inconsistent HTTP configurations across the repository.

## Alternatives

- Standard library HTTP client facilities (rejected)
  Rejected because: Standard library HTTP interfaces require verbose configuration for headers, timeout management, and JSON payload serialization compared to the requests library.
  When valid: When zero third-party dependencies are strictly permitted in the execution environment.
- Asynchronous HTTP client libraries (deferred)
  Rejected because: Asynchronous clients introduce runtime loop complexity that is unnecessary for simple, sequential automation tasks.
  When valid: When high-concurrency outbound IO operations require non-blocking event loops.

## Risks

- Unbounded network latency causing execution hangs if timeouts are omitted
  Mitigation: Enforce mandatory timeout parameters on all outbound requests.post invocations through static inspection and automated testing.
  Owner: Engineering Team
- Blocking calls degrading throughput in concurrent execution paths
  Mitigation: Restrict synchronous requests library usage to sequential tasks and isolate execution from asynchronous event loops.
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
- Discover the project configuration settings to obtain request timeout constants and endpoint configurations dynamically.
- Ensure sensitive access tokens passed into HTTP headers are retrieved from secure configuration holders rather than hardcoded strings.

## Continuation Context

Verify commands:

- Discover and run the repository static analysis and test validation suites against HTTP client integrations.
- Inspect outbound HTTP call sites to confirm that timeout arguments and expected response handling are present.

Accept when:

- The project test suite passes with all HTTP client interactions verified or mocked.
- All outbound HTTP invocations provide explicit timeout settings and handle non-successful response codes.

## Enforcement

- Verified by: Automated continuous integration pipeline checks
- Verified by: Peer code review verification of outbound network integrations
- Violation handling: Pull requests containing unconfigured HTTP calls or missing timeout parameters are rejected until rectified.
- Exception process: Submit an architectural review request outlining the justification for alternative client mechanisms or timeout exemptions.
