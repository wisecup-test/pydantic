---
version: 2
name: cross-cutting-developers-discover-project-dependency-m-1c21
description: "PyO3 Library Adoption for Serialization Runtime Interfaces: Developers Discover Project Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: 1c217e68-3a14-4316-a56f-3ad2f7df0880
    status: accepted
    candidate_group_id: 683aee7d-4452-43d7-b3ee-a801b19a25b0
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/**
---

# PyO3 Library Adoption for Serialization Runtime Interfaces: Developers Discover Project Dependency Manifest Inspect

Scope: applies to `pydantic-core/src/serializers/**`.

These rules are ALWAYS ACTIVE for:
- Native core serialization modules responsible for converting data structures into host runtime objects or JSON output.
- Type serializer implementations participating in host garbage collection and serialization dispatch.

### Rules

- **R-1C217E68-001** MUST: Developers MUST discover the project dependency manifest and inspect the repository lock artifact to determine and verify the exact resolved version of PyO3 before writing or updating serialization code.

### Verify

- Discover the workspace dependency manifest and execute the primary native build and test harness.
- Run the project integration test suite targeting native serialization contracts, verifying garbage collection traversal and error propagation.
- Execute repository linters and static verification checks to confirm compliance with public serialization contracts.

**Accept when:**

- All serializer test suites execute without errors, confirming correct output for both to_python and to_json pathways.
- Garbage collection traversal tests pass without detecting uncollected reference cycles or leaked host objects.
- Type error test assertions verify that invalid inputs consistently trigger PyTypeError at the language boundary.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites running native serialization unit tests and host runtime integration tests.
- Verified by: Peer code review verifying adherence to PyO3 serializer contracts and garbage collection traversal implementations.
- Violation handling: Pull requests omitting required serializer contracts, PyGcTraverse implementations, or lock verification will be blocked from merging.
- Violation handling: Static analysis warnings regarding unhandled boundary exceptions must be resolved prior to release.
- Exception process: Any departure from standard PyO3 serializer contracts requires architectural review and explicit sign-off from the core runtime team.
</enforcement>
