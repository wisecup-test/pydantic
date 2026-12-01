---
version: 2
name: 3f3659f3-c1ba-45cb-a481-0109f66dde78-adoption-of-ahash-for-high-performance-set-collections-engineers-discover-project-dependency-manifest-lock
description: "Adoption of ahash for High-Performance Set Collections: Engineers Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 3f3659f3-c1ba-45cb-a481-0109f66dde78
    status: accepted
    candidate_group_id: 9f58a6dc-c1c9-4cbc-af4b-f6f439b09ba1
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of ahash for High-Performance Set Collections: Engineers Discover Project Dependency Manifest Lock

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- Core validation and serialization pipelines require fast set membership evaluation to validate arguments and filter serialized object keys.
- Default associative collections introduce unnecessary hashing overhead on critical execution paths where denial-of-service resilience is not a primary concern.
- Static analysis identifies consistent adoption of ahash::AHashSet across validator contracts and serialization filter interfaces to accelerate membership testing.

## Problem Statement

High-throughput argument validation and key filtering routines encounter latency bottlenecks when relying on default hash algorithms. The engine requires a high-performance hash set collection across validation and serialization layers without sacrificing memory safety or API ergonomics.

## Decision

- **R-3F3659F3-001** MUST: Engineers MUST discover the project dependency manifest and lock artifact to resolve the exact dependency version before integrating or updating ahash collection types.

## Policy Block

In scope:

- Internal validation argument evaluation routines.
- Serialization key and index filtering routines.
- In-memory membership lookup sets in core processing pipelines.

Out of scope:

- Public API boundary interfaces where standard library types are required for general compatibility.
- External untrusted network ingest components exposed directly to untrusted hash collision attacks.

Exceptions:

- **EXC-20-001** A module requires strict cross-process or cross-platform hash determinism across distinct executions.
  Approval: Architecture Review Board
  Documentation: Document hash determinism requirements and security threat model in the component technical specification.

## Rationale

- Adopting ahash::AHashSet significantly reduces lookup latency in critical execution loops compared to default randomized hashing algorithms.
- Centralizing on ahash across argument validators and serialization filters maintains uniform collection semantics and memory layout across core modules.
- Static evidence across validation contracts confirms that ahash provides sufficient collision resistance for internal argument indexing and serialization filtering.

## Consequences

Positive:

- Accelerated membership testing and lookup performance across validator and serialization pipelines.
- Consistent collection type usage across argument processing and filter components.
- Reduced computational overhead in core processing loops.

Negative:

- Introduction of an external dependency requiring ongoing maintenance and lockfile audit.
- Non-cryptographic hashing properties mean hash states must not be exposed to untrusted adversarial inputs where algorithmic complexity attacks are a threat vector.

## Alternatives

- Standard Library HashSet (rejected)
  Rejected because: Default standard library hash collections prioritize cryptographic denial-of-service resilience at the cost of execution speed, degrading throughput in critical validation loops.
  When valid: When hashing untrusted external keys susceptible to algorithmic complexity attacks without pre-validation.
- Custom Bitmask or Vector-Based Linear Scan (rejected)
  Rejected because: Linear searches and custom bitmasks increase maintenance complexity and scale poorly when argument and key filter sets grow beyond small fixed bounds.
  When valid: When key counts are statically guaranteed to remain strictly under small fixed thresholds.

## Risks

- Algorithmic complexity vulnerabilities if untrusted external inputs dictate hash keys without prior validation.
  Mitigation: Ensure inputs are validated or schema-bounded before inserting keys into ahash::AHashSet collections.
  Owner: Core Engineering Team
- Version skew or breaking changes in underlying collection implementations across dependency upgrades.
  Mitigation: Adhere to the mandatory lock-version grounding policy and run regression suites against pinned dependency artifacts.
  Owner: Core Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Verify that target architecture hardware features are accounted for by relying on the library internal fallback logic when specific instruction sets are unavailable.
- Ensure argument validator structures and serialization filters encapsulate collection state privately behind public contract interfaces.

## Continuation Context

Verify commands:

- Discover the project build and test orchestration commands from repository configuration and execute the complete test suite to verify collection compatibility.
- Discover the repository static analysis and linting verification directives and execute them to ensure no unapproved collection types are introduced in validation paths.
- Inspect the project lock artifact to confirm the resolved dependency version matches documented security and architectural constraints.

Accept when:

- The project test suite executes successfully with all validator and serialization filtering assertions passing.
- Static analysis checks pass without reporting unapproved collection usage or lint violations.
- Dependency resolution confirms that collection types resolve strictly to the pinned dependency version in the lock artifact.

## Enforcement

- Verified by: Automated continuous integration pipeline execution of unit, integration, and lint verification suites.
- Verified by: Peer code review mandatory checks on all modifications to validator and serializer modules.
- Violation handling: Automated pipeline rejection on build failures, static analysis errors, or unapproved dependency introductions.
- Violation handling: Pull request blocking until non-compliant collection types are replaced with ahash::AHashSet.
- Exception process: Submit an architectural exception request detailing the necessity for alternative hashing, along with a security review and mitigation plan, to the lead maintainers.
