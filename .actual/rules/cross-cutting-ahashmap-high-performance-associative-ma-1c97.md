---
version: 2
name: cross-cutting-ahashmap-high-performance-associative-ma-1c97
description: "Adoption of ahash::AHashMap for High-Performance Associative Mappings: Before Adding Updating Map Collection Dependency"
metadata:
  actual:
    adr_id: 1c976f11-6f94-46d9-a59e-bbdbe1662fe4
    status: accepted
    candidate_group_id: fe6e1f00-896e-486d-9ec2-a494760dbbce
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of ahash::AHashMap for High-Performance Associative Mappings: Before Adding Updating Map Collection Dependency

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal key-value lookup structures within serialization, error dispatch, and definition subsystems.
- In-memory caching and indexing tables populated from trusted internal schemas or program definitions.

### Rules

- **R-1C976F11-001** MUST: Before adding or updating the map collection dependency, developers MUST inspect the repository lock artifact to determine and adhere to the exact resolved dependency version.

### Verify

- Discover the project manifest and execute the repository build validation script to confirm dependency compilation.
- Discover and execute the repository test suite to verify internal lookup and serialization correctness.
- Execute the repository benchmark runner to evaluate hashing and lookup throughput gains across internal data structures.

**Accept when:**

- All internal map instances across core serialization, definition, and error formatting modules compile successfully using ahash::AHashMap.
- Automated test suites pass without regressions in model serialization, error dispatch, or definition resolution.
- Benchmark evaluations verify expected latency reduction and throughput consistency across hot lookup paths.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis checks verifying imports and type signatures across core modules.
- Verified by: Mandatory architectural peer review on pull requests introducing associative collections in core pathways.
- Violation handling: Pull requests introducing standard library hash maps in core lookup pathways without documented approval will be blocked during code review.
- Exception process: Submit an architectural exception request accompanied by threat modeling documentation verifying the necessity of cryptographic collision resistance.
</enforcement>
