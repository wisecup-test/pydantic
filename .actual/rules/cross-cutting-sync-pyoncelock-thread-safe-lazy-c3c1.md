---
version: 2
name: cross-cutting-sync-pyoncelock-thread-safe-lazy-c3c1
description: "Adopt pyo3::sync::PyOnceLock for Thread-Safe Lazy Python Object Initialization: Modules Requiring Static Cached Foreign Runtime"
metadata:
  actual:
    adr_id: c3c14ac3-4743-4c10-9bc4-8929d30cb301
    status: accepted
    candidate_group_id: 4859ab5f-b525-4b18-a59f-bbd9a6066a95
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adopt pyo3::sync::PyOnceLock for Thread-Safe Lazy Python Object Initialization: Modules Requiring Static Cached Foreign Runtime

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Native extension modules exposing serialization inference, error categorization, and error location handling that interact with foreign runtime objects.
- Static and module-level variables holding cached foreign runtime objects or exception definitions.

### Rules

- **R-C3C14AC3-001** MUST: Modules requiring static or cached foreign runtime objects, exception types, or interned strings MUST coordinate initialization through pyo3::sync::PyOnceLock cells.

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
