---
version: 2
name: f5fb160a-2527-4fe4-a5a7-3a6db7df728d-basemodel-schema-validation-for-external-service-contracts-before-implementing-modifying-dependencies-supporting-schema
description: "BaseModel Schema Validation for External Service Contracts: Before Implementing Modifying Dependencies Supporting Schema"
metadata:
  actual:
    adr_id: f5fb160a-2527-4fe4-a5a7-3a6db7df728d
    status: accepted
    candidate_group_id: 8c57c724-30bf-4c31-9012-c81252b00b77
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# BaseModel Schema Validation for External Service Contracts: Before Implementing Modifying Dependencies Supporting Schema

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/actions/people/**`

## Context

- External service interactions receive remote payloads that may contain unvalidated, unexpected, or schema-breaking data structures.
- Direct consumption of untyped dictionary structures across integration layers exposes internal processing logic to key errors, null reference faults, and malformed inputs.
- Sensitive credentials utilized in external request headers must remain isolated from logging, serialization, and telemetry pipelines.
- Integration routines require deterministic structural guarantees and strict type boundaries before propagating entity data to downstream processing domains.

## Problem Statement

Unvalidated external service payloads and ad-hoc dictionary parsing introduce security vulnerabilities, contract ambiguity, and runtime failures across boundary integration points. Without formal schema validation and disciplined secret handling, unverified upstream responses can cause silent data corruption or inadvertently expose authentication tokens in application logs.

## Decision

- **R-F5FB160A-001** MUST: Before implementing or modifying dependencies supporting schema validation, the engineering team MUST locate the repository dependency manifest and lock artifact to inspect and bind to the exact resolved library version.

## Policy Block

In scope:

- Boundary integration components that consume external HTTP or GraphQL endpoints.
- Data deserialization routines processing incoming external structured payloads.
- Configuration management components handling sensitive access tokens.

Out of scope:

- Internal inter-function calls passing native in-memory primitives within core domain modules.
- Static asset handling and non-structured binary data streaming.

Exceptions:

- **EXC-42-001** High-throughput streaming endpoints where full schema deserialization introduces unacceptable latency overhead and payload structure is verified via cryptographic signatures.
  Approval: Lead Security Architect
  Documentation: Document the performance benchmark data and signature verification mechanism in the component design log.

## Rationale

- Enforcing structured BaseModel validation upon receipt of external payloads guarantees immediate failure on invalid responses, preventing silent runtime faults deep in business logic.
- Encapsulating credential handling through dedicated secret accessors prevents token leakage into application monitoring and error traces.
- Composed type hierarchies provide compile-time and static analysis guarantees for downstream consumers while centralizing upstream schema mutation handling.

## Consequences

Positive:

- Eliminates unexpected runtime key errors and type mismatches through strict boundary payload validation.
- Prevents accidental credential leakage into application logs and execution telemetry.
- Establishes a single source of truth for external data contracts across integration boundaries.

Negative:

- Introduces computational overhead during recursive deserialization and validation of extensive payload structures.
- Requires continuous maintenance of local schema definitions as external service API schemas change over time.

## Alternatives

- Manual dictionary parsing with standard dictionary access and manual key checks (rejected)
  Rejected because: Manual dictionary validation is error-prone, duplicates defensive assertions across modules, and fails to provide static type enforcement or automated secret masking.
  When valid: Lightweight single-purpose scripts with no external dependencies and trivial response formats.
- Standard library dataclasses without input validation logic (rejected)
  Rejected because: Standard dataclasses perform no runtime validation or type coercion by default, allowing malformed payload data to pass through boundaries undetected.
  When valid: Internal transfer objects where upstream data has already been validated and sanitized.

## Risks

- External service upstream schema changes may cause schema validation rejections and halt downstream processing.
  Mitigation: Design schemas with permissive handling for non-critical optional attributes and implement automated integration contract tests.
  Owner: Engineering Team
- Performance degradation when parsing and validating deeply nested response structures.
  Mitigation: Profile payload deserialization and extract only the necessary sub-trees required for operational needs.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Define entity models representing external nodes with explicit type annotations, marking optional fields with nullability to handle absent response values safely.
- Isolate secret values within dedicated configuration structures and extract sensitive values exclusively at invocation boundaries using get_secret_value.

## Continuation Context

Verify commands:

- Discover and execute the repository unit test suite covering boundary schema validation and error deserialization routines.
- Discover and execute the repository type checker and static analysis harness to verify model type annotations and secret handling conformance.

Accept when:

- All boundary response parsing test cases pass without runtime type errors or uncaught validation exceptions.
- Static type analysis passes with zero type mismatch errors on all BaseModel definitions and field access sites.
- Automated test suites confirm secret token values are never printed in plain text during configuration serialization or error reporting.

## Enforcement

- Verified by: Automated continuous integration pipelines validating unit tests and static type checking across pull requests.
- Verified by: Mandatory architectural peer review of newly introduced external service contract models.
- Violation handling: Pull requests failing schema validation tests or containing unvalidated dictionary access will be blocked from merging.
- Violation handling: Code reviews will reject pull requests that expose raw secret fields or bypass structured model parsing at integration boundaries.
- Exception process: Submit an exception request detailing the performance or compatibility constraint to the lead architect for formal review and signed approval.
