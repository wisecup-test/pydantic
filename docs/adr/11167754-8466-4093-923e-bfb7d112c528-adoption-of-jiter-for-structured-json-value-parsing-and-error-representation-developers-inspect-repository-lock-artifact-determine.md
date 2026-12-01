---
version: 2
name: 11167754-8466-4093-923e-bfb7d112c528-adoption-of-jiter-for-structured-json-value-parsing-and-error-representation-developers-inspect-repository-lock-artifact-determine
description: "Adoption of jiter for Structured JSON Value Parsing and Error Representation: Developers Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: 11167754-8466-4093-923e-bfb7d112c528
    status: accepted
    candidate_group_id: 56e0a179-8a15-4314-b841-5f1748c523ef
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of jiter for Structured JSON Value Parsing and Error Representation: Developers Inspect Repository Lock Artifact Determine

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/**`

## Context

- High-throughput validation of JSON payloads requires parsing structured data without unnecessary intermediate memory allocations or premature conversion into runtime objects.
- Core input contracts and line error data models require a uniform, strongly typed representation of JSON values that can seamlessly bridge parsing stages and validation error construction.
- The codebase incorporates the jiter library to provide jiter::JsonValue as a primary structured representation for JSON payloads across abstract input processing traits and validation error records.

## Problem Statement

Direct deserialization of JSON payloads through dynamic runtime object models introduces significant conversion latency and memory overhead during high-throughput validation workloads. The system requires an efficient, native JSON value representation that integrates directly with input abstraction traits and line error context without binding core parsing logic directly to foreign runtime object representations.

## Decision

- **R-11167754-001** MUST: Developers MUST inspect the repository lock artifact to determine the exact resolved version of the jiter dependency and verify that all referenced APIs exist in the documentation for that resolved version before implementation.

## Policy Block

In scope:

- Input abstraction contracts and validation traits processing structured JSON data
- Validation line error construction routines capturing input values and location metadata

Out of scope:

- Native host runtime objects already instantiated outside the JSON ingestion pipeline
- Non-JSON structured inputs that implement specialized domain input traits

## Rationale

- Adopting jiter::JsonValue standardizes the memory representation of JSON nodes across both input validation abstractions and error line generation.
- Direct reliance on jiter avoids foreign runtime allocations during initial parsing passes, minimizing allocation overhead and memory fragmentation.
- Consistent derive-based domain modeling around jiter::JsonValue provides cohesive public contracts across input trait implementations and error constructors.

## Consequences

Positive:

- Low-overhead JSON processing directly inside input validation routines improves ingestion performance and avoids intermediate allocations.
- Uniform error reporting interfaces consistently capture failing JSON payloads using jiter::JsonValue without loss of structural fidelity.
- Reduced reliance on external runtime conversion reduces memory allocations on critical validation paths.

Negative:

- Coupling to jiter data structures requires changes to downstream validation logic if JSON value representations evolve.
- Developers must handle dual representations when bridging between native JSON values and host runtime foreign objects.

## Alternatives

- Materializing host runtime dynamic objects for all incoming JSON structures prior to validation (rejected)
  Rejected because: Converting raw JSON payloads into foreign dynamic host objects introduces severe allocation overhead and latency on high-volume validation paths.
  When valid: When validation workflows exclusively operate on pre-existing host runtime objects without direct JSON payload ingestion.
- Adopting standard generic intermediate tree representations from general-purpose serialization libraries (rejected)
  Rejected because: Generic tree representations incur higher memory footprint and do not provide specialized parsing optimizations tailored for input validation and line error location tracking.
  When valid: When application components require general-purpose multi-format serialization beyond dedicated JSON validation pipelines.

## Risks

- API divergence between upstream jiter releases and internal input trait contracts
  Mitigation: Pin resolved dependency versions in repository lock artifacts and validate input abstraction contracts against upstream specifications before upgrading.
  Owner: engineering team
- Incomplete error context translation when mapping jiter parsing errors into validation line errors
  Mitigation: Ensure error constructors consistently wrap jiter::JsonValue within line error location abstractions.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Implementers should ensure all input validation traits handling JSON data consume jiter::JsonValue directly rather than decoding through intermediate string buffers.
- When constructing line error records, preserve location indicators alongside jiter::JsonValue payloads to maintain precise error path resolution.

## Continuation Context

Verify commands:

- Discover the workspace build and test execution configuration from the project repository and run the test suite covering input parsing and error abstractions.
- Execute the repository static analysis and contract verification checks to confirm conformance of input abstraction traits and line error constructors.

Accept when:

- The project test suite passes with all input validation contracts and line error constructors correctly handling jiter::JsonValue inputs.
- Static verification confirms that all public contracts for input abstractions and line errors satisfy required trait bounds without compilation errors.

## Enforcement

- Verified by: Automated continuous integration checks executing compiler validation and unit test suites across all input and error modules
- Verified by: Peer code reviews auditing input trait implementations and error constructors for direct jiter::JsonValue usage
- Violation handling: Pull requests introducing intermediate host runtime conversions for JSON payloads or bypassing jiter::JsonValue in line errors will be blocked until remediated.
- Exception process: Architectural exceptions require written justification documented in an issue and approval from project maintainers.
