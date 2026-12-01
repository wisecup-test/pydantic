---
version: 2
name: cross-cutting-ahashmap-high-performance-associative-ma-8873
description: "Adoption of ahash::AHashMap for High-Performance Associative Mappings: Developers Not Employ Standard Library Cryptographic"
metadata:
  actual:
    adr_id: 8873f606-324d-45ea-921c-1a22524640d6
    status: accepted
    candidate_group_id: fe6e1f00-896e-486d-9ec2-a494760dbbce
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of ahash::AHashMap for High-Performance Associative Mappings: Developers Not Employ Standard Library Cryptographic

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal key-value lookup structures within serialization, error dispatch, and definition subsystems.
- In-memory caching and indexing tables populated from trusted internal schemas or program definitions.

### Rules

- **R-8873F606-001** MUST_NOT: Developers MUST NOT employ standard library cryptographic hash maps in internal serialization, error formatting, or schema definition pipelines unless explicit threat modeling identifies untrusted key-collision vectors.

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
