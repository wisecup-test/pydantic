---
version: 2
name: 51054282-418b-44bb-8dd0-c369fdf6a320-basemodel-protocol-schemas-for-external-api-responses-before-implementing-modifying-schema-definitions-that
description: "BaseModel Protocol Schemas for External API Responses: Before Implementing Modifying Schema Definitions That"
metadata:
  actual:
    adr_id: 51054282-418b-44bb-8dd0-c369fdf6a320
    status: accepted
    candidate_group_id: 5ce2ca62-a628-4129-af65-b464fda599f9
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# BaseModel Protocol Schemas for External API Responses: Before Implementing Modifying Schema Definitions That

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/actions/people/**`

## Context

- Client integrations consuming external GraphQL endpoints receive deeply nested JSON structures representing discussions, issues, authors, and replies.
- Unstructured dictionary indexing across nested external payloads introduces risk of silent failures or unexpected missing key errors during processing.
- External API clients require reliable contract definitions to validate response structures before extracting entity attributes.

## Problem Statement

Unvalidated external API payloads parsed directly from dynamic dictionary representations lead to fragile integration boundaries where upstream schema drift or missing optional fields cause unhandled runtime exceptions.

## Decision

- **R-51054282-001** MUST: Before implementing or modifying schema definitions that depend on external serialization libraries, developers MUST inspect the repository lock artifact to determine the exact resolved dependency version and verify that all referenced schema features are supported.

## Policy Block

In scope:

- External client integrations consuming public or external GraphQL API responses.
- Workflow scripts and modules deserializing remote network payloads into structured data models.

Out of scope:

- Internal inter-process communication where contracts are managed via native language types.
- Static configuration files loaded locally without dynamic remote deserialization.

## Rationale

- BaseModel schema definitions provide declarative data validation and static typing for external response structures, preventing runtime errors caused by missing keys or malformed payloads.
- Encapsulating external protocols in structured schema models isolates changes in upstream API contracts from downstream business logic.
- Explicit timeout parameters and structured logging ensure network failures and non-successful HTTP status responses are observable during automated runs.

## Consequences

Positive:

- Payload validation occurs at the system boundary, catching upstream contract breaks before downstream data processing begins.
- Type annotations on schema fields provide development tooling autocompletion and static type analysis coverage across integration points.
- Nested schema composition maps cleanly to hierarchical external query structures such as nodes and replies.

Negative:

- Defining and maintaining schema classes introduces boilerplate code that must be updated whenever upstream response structures change.
- Runtime model validation incurs computational overhead compared to accessing raw dictionary payloads directly.

## Alternatives

- Direct dynamic dictionary parsing without schema validation (rejected)
  Rejected because: Direct dictionary access lacks schema guarantees, creating vulnerability to unhandled runtime exceptions when external payloads deviate from expected structures.
  When valid: Lightweight throwaway scripts with no maintenance requirements or upstream schema stability dependencies.
- Standard library dataclasses without input validation (rejected)
  Rejected because: Standard dataclasses do not automatically validate field types or handle nested deserialization from unstructured dynamic dictionaries without custom parsing logic.
  When valid: Internal data transfers where all input types are guaranteed to be well-formed by the producing module.

## Risks

- Upstream external API schema modifications can cause deserialization failures at runtime if schemas are strictly enforced.
  Mitigation: Design schemas with permissive optional fields where appropriate and handle schema validation errors with structured logging.
  Owner: Integration engineering team
- Performance degradation when deserializing large external collections of nested nodes into BaseModel instances.
  Mitigation: Scope GraphQL queries to fetch only necessary fields and paginate results using query cursors.
  Owner: Integration engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Construct BaseModel hierarchies mirroring the external API response structure, separating container nodes from leaf entities.
- Ensure secret values used for external API authentication are retrieved through secure secret accessors rather than plaintext strings.

## Continuation Context

Verify commands:

- Discover the project test runner configuration and execute the integration test suite validating schema deserialization against mocked external responses.
- Discover the static type analyzer from the repository toolchain and execute type checking across all external API schema definitions.

Accept when:

- All external API client response parsing tests execute successfully without schema validation failures.
- Static type analysis confirms zero type errors across all BaseModel schema classes and consuming integration routines.

## Enforcement

- Verified by: Continuous integration test execution and static type checking gates.
- Verified by: Peer code review verification ensuring all external endpoint integrations define corresponding BaseModel response schemas.
- Violation handling: Pull requests containing unvalidated dynamic dictionary access for external API responses must be blocked until schemas are defined.
- Exception process: Temporary exceptions require approval from the integration architecture team with an associated tracking ticket for schema completion.
