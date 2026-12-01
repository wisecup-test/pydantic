---
version: 2
name: cross-cutting-network-resource-descriptors-encapsulate-211b
description: "Adoption of pydantic.v1 Compatibility Module for Legacy Validation Contracts: Network Resource Descriptors Encapsulate Connection Properties"
metadata:
  actual:
    adr_id: 211b8d71-6d0b-4678-b8bb-ff9d95601a90
    status: accepted
    candidate_group_id: 42166891-849f-429b-836c-db61cfe93d6e
  scope:
    root: .
    paths:
      - pydantic/v1/**
---

# Adoption of pydantic.v1 Compatibility Module for Legacy Validation Contracts: Network Resource Descriptors Encapsulate Connection Properties

Scope: applies to `pydantic/v1/**`.

These rules are ALWAYS ACTIVE for:
- Modules implementing legacy validation protocols, decorator argument validation, network URL structures, or temporal string parsing within the compatibility boundary.

### Rules

- **R-211B8D71-001** MUST: Network resource descriptors MUST encapsulate connection properties through AnyUrl and structured Parts definitions rather than unvalidated string primitives.

### Verify

- Discover the project test runner from repository manifests and execute the test suite covering the compatibility module.
- Discover the repository type checker and execute validation across the compatibility module namespace.

**Accept when:**

- All compatibility test suites targeting the module namespace execute successfully with zero failures.
- Static type analysis passes without interface signature violations across the compatibility public contracts.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines running test suites across compatibility modules
- Verified by: Mandatory architectural peer review on all modifications touching the compatibility namespace
- Violation handling: Pull requests violating compatibility isolation or introducing unauthorized imports will be blocked from merging
- Violation handling: Defects in legacy contract parsing will be prioritized for regression remediation
- Exception process: Exceptions require documented justification submitted to and approved by core architectural maintainers
</enforcement>
