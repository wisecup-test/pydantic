---
version: 2
name: 0f739946-de2e-4491-b25a-7a90118a01a8-adopt-pyo3-sync-pyoncelock-for-thread-safe-lazy-python-object-initialization-developers-inspect-repository-lock-artifact-determine
description: "Adopt pyo3::sync::PyOnceLock for Thread-Safe Lazy Python Object Initialization: Developers Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: 0f739946-de2e-4491-b25a-7a90118a01a8
    status: accepted
    candidate_group_id: 4859ab5f-b525-4b18-a59f-bbd9a6066a95
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adopt pyo3::sync::PyOnceLock for Thread-Safe Lazy Python Object Initialization: Developers Inspect Repository Lock Artifact Determine

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- Native extension modules require access to shared foreign runtime objects, cached exception types, and interned strings across multiple execution threads.
- Repeated ad-hoc resolution of foreign runtime structures across the foreign function interface boundary introduces measurable performance overhead.
- The codebase standardizes on pyo3::sync::PyOnceLock across serialization inference and error handling components to coordinate thread-safe lazy initialization.

## Problem Statement

Initializing foreign runtime objects and exception types across concurrent execution threads within a native extension module risks data races and performance degradation if lookups are repeatedly performed or coordinated without thread-safe one-time initialization primitives.

## Decision

- **R-0F739946-001** MUST: Developers MUST inspect the repository lock artifact to determine the exact resolved dependency version of the foreign function interface library and verify API compatibility prior to implementing initialization logic.

## Policy Block

In scope:

- Native extension modules exposing serialization inference, error categorization, and error location handling that interact with foreign runtime objects.
- Static and module-level variables holding cached foreign runtime objects or exception definitions.

Out of scope:

- Short-lived local variables allocated and dropped within a single function invocation.
- Pure native data structures that have no interaction with foreign runtime objects or bindings.

## Rationale

- pyo3::sync::PyOnceLock provides a synchronization primitive specifically designed for foreign function interface boundaries, eliminating duplicate runtime lookup overhead.
- Standardizing on pyo3::sync::PyOnceLock across serialization and error handling subsystems provides uniform concurrency guarantees without requiring manual mutex management.
- Observed evidence across multiple modules confirms this pattern reliably avoids race conditions when initializing shared runtime exceptions across concurrent threads.

## Consequences

Positive:

- Thread-safe lazy evaluation prevents race conditions during concurrent initialization of foreign runtime objects.
- Eliminates repeated foreign function interface lookup overhead for frequently raised exceptions and static types.
- Establishes uniform concurrency semantics across serialization and error definition subsystems.

Negative:

- Memory allocated for static pyo3::sync::PyOnceLock instances persists for the lifetime of the process.
- Errors occurring within initialization closures require explicit propagation to prevent uninitialized states or panics.

## Alternatives

- Standard library synchronization primitives without foreign runtime synchronization awareness (rejected)
  Rejected because: Generic synchronization primitives do not account for foreign runtime thread states or runtime object lifetime constraints during initialization.
  When valid: Valid only in standalone native modules that never interact with foreign runtime objects or interpreter threads.
- Per-invocation dynamic lookup of foreign runtime types and exceptions (rejected)
  Rejected because: Repeated foreign function interface queries incur substantial runtime latency and CPU overhead in hot serialization and error handling paths.
  When valid: Valid when target foreign runtime types are dynamically configured at runtime and cannot be known or cached statically.

## Risks

- Failure or recursion during lazy initialization could lead to deadlocks or unrecoverable initialization failures.
  Mitigation: Ensure initialization closures passed to pyo3::sync::PyOnceLock are idempotent and free of circular or recursive runtime invocations.
  Owner: engineering team
- Runtime teardown or multi-context interpreter environments may invalidate cached static references.
  Mitigation: Adhere to foreign runtime lifecycle conventions and avoid retaining interpreter-ephemeral state across runtime teardown boundaries.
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
- Declare static instances of pyo3::sync::PyOnceLock at module scope for recurring foreign runtime exception classes or type references, populating them on initial access via closure.
- Audit initialization closures to ensure foreign runtime tokens are valid and failures are propagated cleanly without leaving synchronization cells in an uninitialized state.

## Continuation Context

Verify commands:

- Discover and run the project native build and test suites to ensure thread-safe initialization passes concurrent execution tests.
- Execute the repository linting and static analysis scripts to verify that static foreign runtime references are encapsulated within approved synchronization cells.

Accept when:

- All concurrent test suites execute without thread races, memory corruption, or initialization panics.
- Static references to foreign runtime types and exception structures initialize correctly on first access and remain stable across threads.

## Enforcement

- Verified by: Continuous integration test suites executing multi-threaded execution scenarios.
- Verified by: Peer code reviews auditing static and global foreign runtime object declarations.
- Violation handling: Pull requests introducing uncoordinated static state or redundant per-invocation type lookups are blocked until resolved.
- Exception process: Architectural exceptions require maintainer review and documented rationale demonstrating why static synchronization is unsuited.
