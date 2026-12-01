---
version: 2
name: cross-cutting-external-client-network-fetch-calls-1db6
description: "Dynamic Version Parameter Extraction via Query Arguments in Worker Boundary: External Client Network Fetch Calls Validate"
metadata:
  actual:
    adr_id: 1db64716-8500-4b86-8987-fd5084b72c34
    status: accepted
    candidate_group_id: 53e366bf-9f31-4735-bae6-ed963e236f73
  scope:
    root: .
    paths:
      - pydantic-core/wasm-preview/**
---

# Dynamic Version Parameter Extraction via Query Arguments in Worker Boundary: External Client Network Fetch Calls Validate

Scope: applies to `pydantic-core/wasm-preview/**`.

These rules are ALWAYS ACTIVE for:
- Worker runtime boundary modules that accept query arguments for external artifact fetching.
- Dynamic asset loading layers in client-side preview execution contexts.

### Rules

- **R-1DB64716-001** MUST: External client network fetch calls MUST validate HTTP response status codes and handle malformed or unexpected responses explicitly before processing response payloads.

### Verify

- Discover and run the project test suite to verify worker query argument parsing and network error handling.
- Discover and execute the repository linting and static analysis checks to validate service boundary error handling.

**Accept when:**

- All automated test suites for worker parameter extraction and asset fetching pass successfully.
- Network failure scenarios produce recorded error logs without terminating the worker thread.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test passes covering worker boundary execution and network error paths.
- Verified by: Peer code reviews for changes to query argument handling or external fetch interfaces.
- Violation handling: Pull requests that omit error handling around external network fetches will be blocked during code review.
- Violation handling: Build failures in automated test suites will prevent deployment of preview worker components.
- Exception process: Exceptions require documented review and approval by the engineering team demonstrating why dynamic parameter extraction is not feasible.
</enforcement>
