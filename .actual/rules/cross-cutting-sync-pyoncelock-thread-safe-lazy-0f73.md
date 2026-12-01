---
version: 2
name: cross-cutting-sync-pyoncelock-thread-safe-lazy-0f73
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

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Native extension modules exposing serialization inference, error categorization, and error location handling that interact with foreign runtime objects.
- Static and module-level variables holding cached foreign runtime objects or exception definitions.

### Rules

- **R-0F739946-001** MUST: Developers MUST inspect the repository lock artifact to determine the exact resolved dependency version of the foreign function interface library and verify API compatibility prior to implementing initialization logic.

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
