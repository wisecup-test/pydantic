---
version: 2
name: cross-cutting-intern-serialization-engine-type-seriali-141c
description: "PyO3 String Interning via pyo3::intern in Serialization Engine: Type Serializers Filtering Components Not Allocate"
metadata:
  actual:
    adr_id: 141cea48-7888-41b8-8d51-0dc90c85a471
    status: accepted
    candidate_group_id: 69437550-2af5-4968-9ede-0882f7b83e72
  scope:
    root: .
    paths:
      - pydantic-core/src/serializers/**
---

# PyO3 String Interning via pyo3::intern in Serialization Engine: Type Serializers Filtering Components Not Allocate

Scope: applies to `pydantic-core/src/serializers/**`.

These rules are ALWAYS ACTIVE for:
- Type serialization modules handling model fields, nullable structures, and attribute inspection
- Field and key filtering components querying recurrent schema keys or dictionary paths
- Foreign function boundary transformations involving static or repetitive string identifiers

### Rules

- **R-141CEA48-001** MUST_NOT: Type serializers and filtering components MUST NOT allocate dynamic foreign string instances for fixed field names, static dictionary keys, or schema attribute identifiers when pyo3::intern can supply an interned reference.

### Verify

- Discover the repository build script or task runner from project configuration and execute the native test suite covering serialization modules.
- Discover the repository linting and static analysis configuration to verify compliance with interning usage policies across foreign function interface boundaries.
- Discover the benchmark execution harness from repository documentation and run the serialization throughput regression suite.

**Accept when:**

- All native test suites covering type serializers and schema filtering complete with zero failures.
- Static analysis confirms pyo3::intern is used for static schema field identifiers without dynamic string leakage.
- Serialization benchmarks demonstrate no regression in throughput or boundary allocation metrics.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Pull request code reviews focusing on foreign function interface boundary allocations
- Verified by: Continuous integration pipeline executing automated test validation and benchmark regressions
- Verified by: Static analysis linter rules verifying restricted usage of interning primitives
- Violation handling: Pull requests introducing uninterned static strings in serialization hot paths or applying interning to dynamic values will be blocked from merging until corrected
- Exception process: Submit an architectural exception request detailing the cardinality characteristics and throughput requirements for review by serialization runtime leads
</enforcement>
