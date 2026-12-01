---
version: 2
name: 8873f606-324d-45ea-921c-1a22524640d6-adoption-of-ahash-ahashmap-for-high-performance-associative-mappings-developers-not-employ-standard-library-cryptographic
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

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- Core engine subsystems execute high-frequency associative lookups during model serialization, schema definition resolution, and error message formatting.
- Default standard library hash maps employ cryptographic hashing designed to resist adversarial collision attacks, introducing computational overhead on trusted internal keys.
- Static analysis across core modules demonstrates uniform adoption of ahash::AHashMap for model field builders, error definitions, and schema metadata registries.

## Problem Statement

Internal metadata lookups across serialization routines, error formatting paths, and schema definition registries execute repeatedly on critical execution paths. Using standard hashing implementations incurs unnecessary CPU overhead from cryptographic defenses on trusted internal strings, degrading engine throughput without security benefit.

## Decision

- **R-8873F606-001** MUST_NOT: Developers MUST NOT employ standard library cryptographic hash maps in internal serialization, error formatting, or schema definition pipelines unless explicit threat modeling identifies untrusted key-collision vectors.

## Policy Block

In scope:

- Internal key-value lookup structures within serialization, error dispatch, and definition subsystems.
- In-memory caching and indexing tables populated from trusted internal schemas or program definitions.

Out of scope:

- External data structures exposed directly to unauthenticated, untrusted user inputs where algorithmic complexity attacks are a threat.
- Persistent storage structures requiring stable, deterministically reproducible hash orderings across process executions.

Exceptions:

- **EXC-001** An associative collection processes untrusted, unvalidated external user input subject to hash collision denial-of-service risks.
  Approval: Architecture and Security Review Team sign-off
  Documentation: Security threat assessment and benchmark rationale attached to the pull request.

## Rationale

- Static analysis across model serializers, error definitions, and schema definitions demonstrates consistent reliance on ahash::AHashMap for in-memory associative storage.
- ahash provides accelerated non-cryptographic hashing designed specifically for in-memory data structures, minimizing hashing latency on critical execution paths.
- Internal compiler and engine lookups operate on trusted keys, making standard cryptographic resistance redundant while penalizing operational throughput.

## Consequences

Positive:

- Reduced CPU overhead and hashing latency during high-frequency field serialization and definition lookups.
- Consistent associative container implementation across core serialization, definition, and error formatting subsystems.
- Hardware-accelerated hashing utilization where supported by the target host architecture.

Negative:

- Absence of cryptographic HashDoS protection if internal map instances are inadvertently exposed to untrusted external key inputs.
- Non-deterministic iteration order across executions, requiring explicit sorting passes when deterministic output ordering is mandated.
- Introduction of an external crate dependency for foundational associative data structure capabilities.

## Alternatives

- Standard library HashMap with default state hashing (rejected)
  Rejected because: Default cryptographic hashing imposes measurable CPU and latency overhead on hot internal serialization and error lookup loops.
  When valid: Valid when associative collections are exposed directly to adversarial public inputs vulnerable to hash collision attacks.
- BTreeMap for core associative collections (rejected)
  Rejected because: Logarithmic lookup latency and tree pointer indirection yield lower throughput than constant-time hash tables for core definition registries.
  When valid: Valid when stable key ordering or range scanning across keys is strictly required.

## Risks

- Accidental exposure of ahash::AHashMap to adversarial input resulting in algorithmic complexity denial-of-service.
  Mitigation: Enforce policy scope boundaries prohibiting ahash::AHashMap in unvalidated public-facing input pipelines.
  Owner: Architecture and Security Review Team
- Hash stability assumptions broken across process restarts or dependency upgrades.
  Mitigation: Mandate explicit key sorting before serialization or formatting whenever output ordering must be deterministic.
  Owner: Core Subsystem Maintainers

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Pre-allocate map capacity using capacity reservation patterns when entry count is known ahead of time to eliminate reallocation overhead.
- Pair ahash::AHashMap with borrowed or reference-counted string wrappers when keys are shared across multiple components to prevent duplicate allocations.

## Continuation Context

Verify commands:

- Discover the project manifest and execute the repository build validation script to confirm dependency compilation.
- Discover and execute the repository test suite to verify internal lookup and serialization correctness.
- Execute the repository benchmark runner to evaluate hashing and lookup throughput gains across internal data structures.

Accept when:

- All internal map instances across core serialization, definition, and error formatting modules compile successfully using ahash::AHashMap.
- Automated test suites pass without regressions in model serialization, error dispatch, or definition resolution.
- Benchmark evaluations verify expected latency reduction and throughput consistency across hot lookup paths.

## Enforcement

- Verified by: Continuous integration static analysis checks verifying imports and type signatures across core modules.
- Verified by: Mandatory architectural peer review on pull requests introducing associative collections in core pathways.
- Violation handling: Pull requests introducing standard library hash maps in core lookup pathways without documented approval will be blocked during code review.
- Exception process: Submit an architectural exception request accompanied by threat modeling documentation verifying the necessity of cryptographic collision resistance.
