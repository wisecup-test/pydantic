---
version: 2
name: b930c10f-3209-4d2b-af2c-36fd5caa88a0-adoption-of-speedate-microsecondsprecisionoverflowbehavior-for-temporal-input-parsing-decoders-requiring-strict-conformance-upstream-format
description: "Adoption of speedate MicrosecondsPrecisionOverflowBehavior for Temporal Input Parsing: Decoders Requiring Strict Conformance Upstream Format"
metadata:
  actual:
    adr_id: b930c10f-3209-4d2b-af2c-36fd5caa88a0
    status: accepted
    candidate_group_id: 1afdd445-a8c1-48fb-8c6c-4b9644c6c3eb
  scope:
    root: .
    paths:
      - pydantic-core/src/input/**
---

# Adoption of speedate MicrosecondsPrecisionOverflowBehavior for Temporal Input Parsing: Decoders Requiring Strict Conformance Upstream Format

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic-core/src/input/**`

## Context

- Ingestion modules process temporal values originating from distinct payload representations, requiring consistent date and time conversion semantics.
- Sub-second precision in date and time strings can exceed the microsecond resolution supported by internal representations, leading to divergent parsing results if overflow policies are uncoordinated.
- The speedate library provides dedicated precision handling types, specifically MicrosecondsPrecisionOverflowBehavior, to parameterize overflow semantics during date-time parsing.
- Adopting a shared overflow behavior across input parsing modules establishes deterministic temporal parsing semantics regardless of payload encoding.

## Problem Statement

Different input decoders must process temporal string and structured representations consistently, but timestamp inputs frequently contain fractional-second precision exceeding internal microsecond storage capacity. Without an explicit, shared precision overflow strategy across input handling modules, different decoders risk applying inconsistent rounding, truncation, or error behavior to identical temporal payloads.

## Decision

- **R-B930C10F-001** MAY: Decoders requiring strict conformance to upstream format specifications MAY configure alternative overflow behaviors supported by speedate::MicrosecondsPrecisionOverflowBehavior where explicit payload contracts demand non-standard overflow treatment.

## Policy Block

In scope:

- Modules responsible for parsing, validating, or converting temporal representations from input payloads into internal date and time representations.
- Input decoders processing string and structured representations containing timestamp values with sub-second precision.

Out of scope:

- Internal operations manipulating already-validated temporal primitives where parsing overflow does not apply.
- Non-temporal scalar validation pathways that do not process date, time, or timestamp representations.

Exceptions:

- **EXC-20-001** An input source adheres to a strict protocol specification that mandates a custom sub-microsecond truncation algorithm incompatible with standard library overflow behaviors.
  Approval: Architecture review approval and explicit test coverage demonstrating format compliance.
  Documentation: Document the protocol-mandated precision requirement and the justification for bypassing the standard overflow configuration in code comments and tracking documentation.

## Rationale

- Utilizing speedate::MicrosecondsPrecisionOverflowBehavior across input decoders prevents divergent behavior when parsing identical timestamps supplied through different input serialization formats.
- Centralizing precision overflow policy management within the adopted library minimizes duplicate parsing logic across independent input decoder implementations.
- Establishing an explicit contract for microsecond overflow handling prevents subtle data truncation errors and ensures reproducible validation outcomes.

## Consequences

Positive:

- Guarantees consistent fractional-second resolution and overflow semantics across all supported input formats.
- Eliminates redundant microsecond rounding and truncation implementations across input parsing routines.
- Clarifies temporal precision failure and overflow contracts at validation boundaries.

Negative:

- Couples input parsing components directly to the external interface and behavioral semantics of the speedate library.
- Restricts decoder flexibility to the set of overflow behaviors supported by the upstream speedate type definitions.

## Alternatives

- Implement proprietary timestamp parsing and microsecond overflow routines independently within each input decoder. (rejected)
  Rejected because: Custom implementations across separate decoders increase maintenance overhead, introduce risks of behavioral divergence, and duplicate boundary checking logic.
  When valid: When zero external dependencies are permitted or when target environments require specialized arithmetic formats.
- Delegate all temporal parsing to generic string splitting and floating-point conversion routines. (rejected)
  Rejected because: Floating-point conversions introduce precision drift and fail to maintain exact integer microsecond representations required for timestamp fidelity.
  When valid: When sub-second accuracy is non-critical and performance constraints outweigh precision fidelity.

## Risks

- Upstream library modifications to speedate::MicrosecondsPrecisionOverflowBehavior enumeration variants could break decoder compatibility during dependency updates.
  Mitigation: Pin dependencies via the project lock artifact and enforce automated regression suites covering edge-case timestamp overflow behavior across all decoders.
  Owner: Engineering Team
- Inconsistent overflow configuration across separate decoder modules could lead to format-dependent validation discrepancies.
  Mitigation: Construct shared parsing configurations or factory functions that distribute identical overflow policy settings across all input decoder instances.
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
- Configure speedate::MicrosecondsPrecisionOverflowBehavior explicitly at decoder initialization rather than relying on default parameter assumptions.
- Verify that all input decoders handling temporal strings invoke the configured overflow behavior consistently when fractional seconds exceed six decimal digits.

## Continuation Context

Verify commands:

- Discover the workspace build system from repository metadata and run the project's standard static analysis suite.
- Execute the core test suite through the discovered task runner to validate temporal input parsing behavior.

Accept when:

- Static analysis checks pass without errors across all input parsing modules.
- All temporal parsing test cases, including microsecond overflow edge cases, pass successfully across all input formats.

## Enforcement

- Verified by: Automated continuous integration pipeline execution on all pull requests.
- Verified by: Architectural and peer code review of input decoding and validation modules.
- Violation handling: Pull requests introducing uncoordinated temporal precision handling or bypassing speedate::MicrosecondsPrecisionOverflowBehavior are blocked until updated to adhere to established parsing contracts.
- Exception process: Submit an architectural exception request detailing the protocol-mandated precision requirement, approved by the engineering architecture team and accompanied by comprehensive regression tests.
