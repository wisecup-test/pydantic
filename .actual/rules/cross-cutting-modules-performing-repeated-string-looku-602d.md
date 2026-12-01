---
version: 2
name: cross-cutting-modules-performing-repeated-string-looku-602d
description: "PyO3 IntoPyObjectExt and Object Conversion Architecture: Modules Performing Repeated String Lookups Attribute"
metadata:
  actual:
    adr_id: 602d3768-6086-42fa-9e72-8d012728c345
    status: accepted
    candidate_group_id: 3c3586a4-fd50-419c-8634-033a2bc08aaa
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# PyO3 IntoPyObjectExt and Object Conversion Architecture: Modules Performing Repeated String Lookups Attribute

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- All native modules implementing validators, serializers, and input parsers that interact directly with Python runtime structures.
- All boundary types requiring conversion from native data representations into Python objects.

### Rules

- **R-602D3768-001** MUST: Modules performing repeated string lookups, attribute matching, or dictionary key lookups with static identifiers across the runtime boundary MUST utilize pyo3::intern to cache references.

### Verify

- Discover the workspace build and test runner scripts from the repository configuration to execute all unit and integration test suites.
- Discover and run the static analysis and linter verification commands configured in the repository to validate foreign function interface types and trait implementations.
- Discover and execute the type-checking and compilation verification target defined in the build configuration to ensure interface conformity across native boundaries.

**Accept when:**

- All unit and integration tests covering native-to-Python type conversion pass without memory safety or runtime errors.
- Static analysis checks confirm all conversions adhere to pyo3::IntoPyObjectExt and pyo3::intern usage rules without reported linter warnings.
- Workspace compilation verifies that all module boundaries satisfy type safety contracts without unresolved symbol or trait errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration build checks verifying compilation and test pass rates across all target architectures.
- Verified by: Pull request reviews by core maintainers verifying adherence to PyO3 conversion conventions.
- Verified by: Automated linter and static verification routines configured in the project pipeline.
- Violation handling: Pull requests introducing raw pointer conversions or non-standard FFI bindings without approval will be blocked during automated verification.
- Violation handling: Violations discovered in active modules must be refactored to use standard PyO3 conversion traits before release merging.
- Exception process: Exceptions require architectural review and sign-off by the systems engineering team documented in an architecture decision addendum.
- Exception process: Any bypassed conversion trait must include concrete profiling data demonstrating why standard conversion mechanisms are insufficient.
</enforcement>
