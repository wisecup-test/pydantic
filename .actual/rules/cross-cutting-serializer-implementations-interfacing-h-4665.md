---
version: 2
name: cross-cutting-serializer-implementations-interfacing-h-4665
description: "PyO3 Library Adoption for Serialization Runtime Interfaces: Serializer Implementations Interfacing Host Runtime Execution"
metadata:
  actual:
    adr_id: 4665db35-2de9-4253-9576-30dbb773c680
    status: accepted
    candidate_group_id: 683aee7d-4452-43d7-b3ee-a801b19a25b0
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/**
---

# PyO3 Library Adoption for Serialization Runtime Interfaces: Serializer Implementations Interfacing Host Runtime Execution

Scope: applies to `pydantic-core/src/serializers/**`.

These rules are ALWAYS ACTIVE for:
- Native core serialization modules responsible for converting data structures into host runtime objects or JSON output.
- Type serializer implementations participating in host garbage collection and serialization dispatch.

### Rules

- **R-4665DB35-001** MUST: All serializer implementations interfacing with host runtime execution environments MUST adopt PyO3 interface contracts to govern serialization dispatch, lifecycle protocols, and boundary exception propagation.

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
