---
version: 2
name: da49a316-dbc0-40d4-9183-2f7a56375957-adoption-of-enum-module-for-configuration-and-protocol-specification-consumers-discover-project-dependency-manifest-authoritative
description: "Adoption of enum Module for Configuration and Protocol Specification: Consumers Discover Project Dependency Manifest Authoritative"
metadata:
  actual:
    adr_id: da49a316-dbc0-40d4-9183-2f7a56375957
    status: accepted
    candidate_group_id: 5a6b6c39-db03-4763-b617-70a5bee5bffd
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of enum Module for Configuration and Protocol Specification: Consumers Discover Project Dependency Manifest Authoritative

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic/**`

## Context

- Core validation and parsing subsystems require strictly bounded sets of operational options for behavior configuration and payload serialization format selection.
- Using unconstrained string primitives across distributed model definitions introduces risks of typo errors, invalid runtime states, and lack of IDE autocompletion or static type checking.
- System components must maintain seamless backward compatibility with string-based serialization mechanisms while enforcing closed-set type safety at module boundaries.
- Adoption of string-backed enumerations from the standard library unifies option handling across model configuration, parser dispatch, and encoding pipelines.

## Problem Statement

Managing configuration options and serialization protocols across extensive data-modeling components using arbitrary string primitives leads to silent runtime failures, configuration drift, and weak typing guarantees. The architecture requires a consistent, type-safe mechanism to define discrete option domains that enforces valid selections during static analysis and runtime evaluation while remaining natively serializable across internal and external boundaries.

## Decision

- **R-DA49A316-001** MUST: Consumers MUST discover the project dependency manifest and authoritative lock artifact to verify the runtime environment baseline prior to implementing or modifying enumeration types.

## Policy Block

In scope:

- Configuration schemas, model behavior controls, and parsing protocol dispatch interfaces across core data-modeling libraries.
- Type signatures and validation pathways defining discrete, bounded option sets.

Out of scope:

- Unbounded dynamic string values, free-form text input, and arbitrary user-supplied metadata fields.
- Internal numeric flags and bitwise state masks that do not interface with external serialization layers.

Exceptions:

- **EXC-20-001** Interfacing with external third-party protocols that require dynamic or runtime-registered string constants.
  Approval: Architecture Review Committee
  Documentation: Document the external protocol constraints and register a fallback validation mechanism in the module documentation.

## Rationale

- Evidence across multiple core modules demonstrates consistent adoption of string-backed enumeration classes to formalize valid configuration states and protocol choices.
- Inheriting from both the string primitive and the standard enumeration type bridges static type guarantees with runtime string compatibility, avoiding overhead in encoding pipelines.
- Centralizing discrete option sets within explicit enumeration types eliminates duplicate string constants and reduces divergence across parsing and configuration layers.

## Consequences

Positive:

- Eliminates runtime errors arising from invalid or mistyped configuration strings across data-modeling workflows.
- Enables robust static type checking, auto-completion, and refactoring safety across consuming modules.
- Maintains seamless backward compatibility with string serialization pipelines without requiring custom serializer mappings.

Negative:

- Requires explicit enumeration definitions and maintenance overhead for every new configuration or protocol option.
- Dual inheritance from string and enumeration primitives introduces subtle behavioral differences during type reflection and introspection.

## Alternatives

- Unconstrained string literal constants (rejected)
  Rejected because: Fails to provide compile-time exhaustive checking, allowing typos and invalid options to pass undetected until runtime.
  When valid: Only valid in rapid prototyping environments with minimal validation requirements.
- Standard integer enumerations without string inheritance (rejected)
  Rejected because: Breaks human-readable configuration inputs and requires explicit bidirectional mapping layers for string-based serialization protocols.
  When valid: Valid when optimizing strictly for binary serialization compact representations or memory-constrained bitmasking.

## Risks

- Inadvertent comparison bugs when comparing string enumerations with mismatched casing or unnormalized raw strings.
  Mitigation: Enforce strict normalization at parsing boundaries and validate membership against enumeration values before internal processing.
  Owner: engineering team
- Introspection anomalies when reflection utilities evaluate model fields expecting pure primitives rather than enumeration instances.
  Mitigation: Ensure encoders and serialization handlers explicitly account for enumeration types by resolving their underlying primitive values.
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
- When declaring new configuration options, inherit from both the string primitive and the standard enumeration type to preserve JSON serializability and string equality semantics.
- Export enumeration classes from public API entry points to ensure consumers can reference concrete enumeration members rather than raw string values.

## Continuation Context

Verify commands:

- Discover and run the project static type checker to verify that all enumeration usages conform to declared types without unsafe string assignments.
- Discover and execute the project automated test suite to confirm that configuration options and protocol serialization handle enumeration members as expected.

Accept when:

- Static type verification passes across all modules defining or consuming enumeration types with zero type errors.
- All test suites validating configuration parsing, model behavior, and protocol serialization pass without regression.

## Enforcement

- Verified by: Automated continuous integration checks executing static type analysis and test suites.
- Verified by: Mandatory peer code reviews checking adherence to string enumeration standards for new configuration options.
- Violation handling: Pull requests introducing raw unconstrained strings for bounded configuration options will fail review and must be refactored into enumerations.
- Violation handling: Automated static analysis failures blocking merge until type annotations are properly aligned.
- Exception process: Submit an architectural exception request detailing why a dynamic string or external protocol prevents enumeration adoption, subject to lead engineer sign-off.
