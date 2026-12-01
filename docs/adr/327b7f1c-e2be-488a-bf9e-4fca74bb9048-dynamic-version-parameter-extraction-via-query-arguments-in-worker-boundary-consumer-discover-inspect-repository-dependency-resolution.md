---
version: 2
name: 327b7f1c-e2be-488a-bf9e-4fca74bb9048-dynamic-version-parameter-extraction-via-query-arguments-in-worker-boundary-consumer-discover-inspect-repository-dependency-resolution
description: "Dynamic Version Parameter Extraction via Query Arguments in Worker Boundary: Consumer Discover Inspect Repository Dependency Resolution"
metadata:
  actual:
    adr_id: 327b7f1c-e2be-488a-bf9e-4fca74bb9048
    status: accepted
    candidate_group_id: 53e366bf-9f31-4735-bae6-ed963e236f73
  scope:
    root: .
    paths:
      - pydantic-core/wasm-preview/**
---

# Dynamic Version Parameter Extraction via Query Arguments in Worker Boundary: Consumer Discover Inspect Repository Dependency Resolution

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/wasm-preview/**`

## Context

- Client-side preview environments require loading specific builds dynamically without rebuilding the container bundle.
- URL query argument inspection provides a runtime mechanism to resolve parameter values such as version identifiers at execution time.
- Network retrieval of assets based on runtime query parameters exposes an external boundary that handles unexpected responses and network failures.

## Problem Statement

Client-side runtime environments that dynamically fetch external build artifacts must manage parameter extraction, network retrieval, and error handling through a consistent service boundary without introducing unbounded parameter consumption.

## Decision

- **R-327B7F1C-001** MUST: The consumer MUST discover and inspect the repository dependency resolution artifact to verify that requested runtime versions conform to supported lock ranges before delegating execution.

## Policy Block

In scope:

- Worker runtime boundary modules that accept query arguments for external artifact fetching.
- Dynamic asset loading layers in client-side preview execution contexts.

Out of scope:

- Static assets bundled directly into the distribution container.
- Server-side internal module resolution executed outside browser worker environments.

## Rationale

- Extracting version parameters from query arguments enables isolated testing of distinct runtime artifacts without bundle regeneration.
- Explicit error handling and logging at the fetch boundary prevents unhandled promise rejections from terminating the worker thread.
- Grounded evidence shows query parameter extraction and network client fetches operating in tandem to route version-specific assets.

## Consequences

Positive:

- Allows flexible runtime selection of artifacts across different preview scenarios.
- Decouples the worker execution harness from statically compiled asset versions.
- Provides standardized error logging when external asset fetching fails.

Negative:

- Introduces runtime failure modes if external endpoints are unreachable or parameters are malformed.
- Lacks compile-time static type verification across the query argument boundary.

## Alternatives

- Hardcoding asset version identifiers directly into the worker script bundle (rejected)
  Rejected because: Eliminates the ability to test alternative artifact versions without recompiling and redeploying the worker bundle
  When valid: When the application distributes a single fixed release with zero dynamic versioning requirements
- Passing runtime version configuration via messaging handshake after worker initialization (deferred)
  Rejected because: Adds asynchronous messaging handshake complexity compared to direct parameter initialization
  When valid: When configuration payloads exceed argument size limits or require authenticated session tokens

## Risks

- Client-provided query arguments may request non-existent or corrupted artifact versions causing fetch errors
  Mitigation: Enforce strict response validation and fallback to a default known-good build on fetch failure
  Owner: engineering team
- Network latency or failure during dynamic asset fetch impairs worker startup time
  Mitigation: Implement client-side caching and comprehensive error logging for all external requests
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Discover the project configuration files to identify the external base URL format used for dynamic artifact distribution.
- Ensure error logging preserves diagnostic status information from failed HTTP responses for debugging worker execution.

## Continuation Context

Verify commands:

- Discover and run the project test suite to verify worker query argument parsing and network error handling.
- Discover and execute the repository linting and static analysis checks to validate service boundary error handling.

Accept when:

- All automated test suites for worker parameter extraction and asset fetching pass successfully.
- Network failure scenarios produce recorded error logs without terminating the worker thread.

## Enforcement

- Verified by: Continuous integration test passes covering worker boundary execution and network error paths.
- Verified by: Peer code reviews for changes to query argument handling or external fetch interfaces.
- Violation handling: Pull requests that omit error handling around external network fetches will be blocked during code review.
- Violation handling: Build failures in automated test suites will prevent deployment of preview worker components.
- Exception process: Exceptions require documented review and approval by the engineering team demonstrating why dynamic parameter extraction is not feasible.
