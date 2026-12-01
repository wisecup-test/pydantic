---
version: 2
name: cross-cutting-sync-pyoncelock-thread-safe-lazy-ef13
description: "Adopt pyo3::sync::PyOnceLock for Thread-Safe Lazy Python Object Initialization: Initialization Closures Passed Pyo3 Sync Pyoncelock"
metadata:
  actual:
    adr_id: ef134b56-8e5f-46e6-b8b6-7c5ba955cffb
    status: accepted
    candidate_group_id: 4859ab5f-b525-4b18-a59f-bbd9a6066a95
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adopt pyo3::sync::PyOnceLock for Thread-Safe Lazy Python Object Initialization: Initialization Closures Passed Pyo3 Sync Pyoncelock

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Native extension modules exposing serialization inference, error categorization, and error location handling that interact with foreign runtime objects.
- Static and module-level variables holding cached foreign runtime objects or exception definitions.

### Rules

- **R-EF134B56-001** SHOULD: Initialization closures passed to pyo3::sync::PyOnceLock SHOULD isolate foreign runtime interactions to minimize lock contention and avoid side-effecting operations during cell population.

### Verify

- Discover and run the project native build and test suites to ensure thread-safe initialization passes concurrent execution tests.
- Execute the repository linting and static analysis scripts to verify that static foreign runtime references are encapsulated within approved synchronization cells.

**Accept when:**

- All concurrent test suites execute without thread races, memory corruption, or initialization panics.
- Static references to foreign runtime types and exception structures initialize correctly on first access and remain stable across threads.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing multi-threaded execution scenarios.
- Verified by: Peer code reviews auditing static and global foreign runtime object declarations.
- Violation handling: Pull requests introducing uncoordinated static state or redundant per-invocation type lookups are blocked until resolved.
- Exception process: Architectural exceptions require maintainer review and documented rationale demonstrating why static synchronization is unsuited.
</enforcement>
