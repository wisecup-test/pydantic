---
version: 2
name: cross-cutting-ahashmap-high-performance-associative-ma-d4a7
description: "Adoption of ahash::AHashMap for High-Performance Associative Mappings: Internal Associative Collections Requiring Fast Key"
metadata:
  actual:
    adr_id: d4a74d3f-7e78-4e28-97ef-82f9ddcc7676
    status: accepted
    candidate_group_id: fe6e1f00-896e-486d-9ec2-a494760dbbce
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of ahash::AHashMap for High-Performance Associative Mappings: Internal Associative Collections Requiring Fast Key

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal key-value lookup structures within serialization, error dispatch, and definition subsystems.
- In-memory caching and indexing tables populated from trusted internal schemas or program definitions.

### Rules

- **R-D4A74D3F-001** MUST: Internal associative collections requiring fast key lookup MUST use ahash::AHashMap as the canonical hash map data structure.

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
