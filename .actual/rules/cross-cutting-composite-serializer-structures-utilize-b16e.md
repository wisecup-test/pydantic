---
version: 2
name: cross-cutting-composite-serializer-structures-utilize-b16e
description: "PyO3 Library Adoption for Serialization Runtime Interfaces: Composite Serializer Structures Utilize Combinedserializer Anyserializer"
metadata:
  actual:
    adr_id: b16e6708-5372-4628-8df3-43cce54d7985
    status: accepted
    candidate_group_id: 683aee7d-4452-43d7-b3ee-a801b19a25b0
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/**
---

# PyO3 Library Adoption for Serialization Runtime Interfaces: Composite Serializer Structures Utilize Combinedserializer Anyserializer

Scope: applies to `pydantic-core/src/serializers/**`.

These rules are ALWAYS ACTIVE for:
- Native core serialization modules responsible for converting data structures into host runtime objects or JSON output.
- Type serializer implementations participating in host garbage collection and serialization dispatch.

### Rules

- **R-B16E6708-001** SHOULD: Composite serializer structures SHOULD utilize CombinedSerializer and AnySerializer constructs with reference-counted shared ownership to coordinate complex multi-branch serialization pipelines.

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
