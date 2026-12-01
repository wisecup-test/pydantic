---
version: 2
name: cross-cutting-validator-structs-that-share-validation-be60
description: "Adopt PyO3 for Core Validator Runtime Interoperability: Validator Structs That Share Validation Logic"
metadata:
  actual:
    adr_id: be60f66d-4312-4424-b12b-8f331db4dac9
    status: accepted
    candidate_group_id: a4d8f520-dcc7-4ad8-9ef2-c886d62918da
  scope:
    root: .
    paths:
      - pydantic-core/src/validators/**
---

# Adopt PyO3 for Core Validator Runtime Interoperability: Validator Structs That Share Validation Logic

Scope: applies to `pydantic-core/src/validators/**`.

These rules are ALWAYS ACTIVE for:
- Core validator structures implementing schema validation logic across host runtime boundaries.
- Foreign function boundary modules interfacing with host runtime dictionaries and callable references.

### Rules

- **R-BE60F66D-001** MUST: Validator structs that share validation logic across execution threads MUST encapsulate inner validator state within std::sync::Arc smart pointers.

### Verify

- Discover the workspace test execution script from repository metadata and run the comprehensive test suite to verify foreign function binding integrity.
- Discover the static analysis and linter scripts defined in repository configuration and execute them to verify compliance with native library binding rules.
- Execute the repository benchmark harness to confirm validation throughput adheres to established latency budgets.

**Accept when:**

- All unit and integration tests exercising validator components compile and pass without memory access violations.
- Static analysis checks confirm that dynamic object interactions adhere to PyO3 API contracts.
- Thread-safety verification confirms all shared validator structures satisfy cross-thread safety requirements.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing across supported host runtime environments.
- Verified by: Peer code review validating adherence to PyO3 type abstractions and std::sync::Arc encapsulation.
- Violation handling: Pull requests introducing unmanaged foreign function interface calls or bypassing PyO3 abstractions will be rejected.
- Violation handling: Compilation or test failures in binding validation routines block branch merging.
- Exception process: Exceptions for direct lower-level runtime invocations require architecture review approval and profiling evidence demonstrating unavoidable overhead.
</enforcement>
