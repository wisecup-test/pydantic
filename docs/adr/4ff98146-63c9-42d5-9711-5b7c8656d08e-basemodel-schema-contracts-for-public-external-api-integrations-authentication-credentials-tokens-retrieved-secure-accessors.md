---
version: 2
name: 4ff98146-63c9-42d5-9711-5b7c8656d08e-basemodel-schema-contracts-for-public-external-api-integrations-authentication-credentials-tokens-retrieved-secure-accessors
description: "BaseModel Schema Contracts for Public External API Integrations: Authentication Credentials Tokens Retrieved Secure Accessors"
metadata:
  actual:
    adr_id: 4ff98146-63c9-42d5-9711-5b7c8656d08e
    status: accepted
    candidate_group_id: 1c2f0756-b7d3-484f-b72e-51b4e7f92de3
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# BaseModel Schema Contracts for Public External API Integrations: Authentication Credentials Tokens Retrieved Secure Accessors

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/actions/people/**`

## Context

- External public API integrations communicate over network boundaries that are prone to schema drift and transient communication errors.
- Raw JSON payloads returned by external GraphQL endpoints require structural guarantees before entity extraction to prevent downstream runtime failures.
- Integration logic requires centralized contract validation schemas that enforce type safety, nullable fields, and nested entity hierarchy definitions.

## Problem Statement

Integrating directly with external GraphQL APIs using unstructured dictionaries exposes consumer code to runtime KeyError exceptions, untyped property access, and silent failures when remote payload structures evolve or return partial error arrays.

## Decision

- **R-4FF98146-001** MUST: Authentication credentials and API tokens MUST be retrieved using secure accessors such as get_secret_value to prevent accidental serialization into logs or diagnostics.

## Policy Block

In scope:

- External client boundaries communicating with public GraphQL APIs
- Data transformation routines converting external API responses into internal domain representations

Out of scope:

- Internal intra-process communication between collocated application components
- Static local file parsing where schema definitions are governed by internal repository constants

Exceptions:

- **EXC-25-001** Ad-hoc debugging scripts or exploratory prototypes operating against ephemeral endpoints where schema models have not yet been formalized
  Approval: Architecture Review Board or Integration Lead
  Documentation: Documented temporary exemption ticket with planned schema delivery milestone

## Rationale

- Enforcing contract schemas via BaseModel structures guarantees that response fields conform to expected types before ingestion by downstream domain logic.
- Encapsulating nested GraphQL connection nodes and replies within dedicated model hierarchies eliminates brittle dictionary key traversals across deep response trees.
- Restricting credential handling to secret accessors protects sensitive tokens from accidental exposure in application logs during configuration dumping.

## Consequences

Positive:

- Early validation failure prevents corrupted or partially formed external API responses from propagating into domain calculations.
- Self-documenting contract models clarify external API expectations directly in code without requiring external schema files.
- Strongly typed models provide static analysis guarantees and predictable access to nested comment and author attributes.

Negative:

- Additional maintenance overhead required to synchronize BaseModel definitions when external public API schemas introduce intentional alterations.
- Marginal deserialization performance cost incurred when instantiating model trees from large GraphQL response node arrays.

## Alternatives

- Raw dictionary indexing with defensive get calls and manual type assertions (rejected)
  Rejected because: Manual dictionary navigation is error-prone, duplicates defensive validation checks across multiple integration functions, and obscures expected response schemas
  When valid: Micro-scripts with minimal payloads where external schema shape is guaranteed to be trivial and immutable
- Generic untyped JSON schema validation wrappers without domain class instantiation (rejected)
  Rejected because: Validates payload structure but leaves domain logic consuming loose dictionaries without typed attribute access or IDE autocompletion
  When valid: Proxy gateways that forward external payloads verbatim without inspecting or extracting specific entity fields

## Risks

- External API schema changes introducing unexpected field types or removing required fields may cause runtime model validation errors
  Mitigation: Design contract models with optional field annotations where appropriate and implement robust error logging for failed responses
  Owner: Integration Engineering Team
- Large GraphQL response batches containing deeply nested nodes could degrade deserialization throughput
  Mitigation: Implement pagination using query variables and cursor limits to process response chunks incrementally
  Owner: Integration Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Define nested response entities using separate BaseModel classes matching external GraphQL connection nodes and edges.
- Utilize secret-wrapper types for authentication tokens to ensure credentials cannot be exposed via configuration serialization or logging utilities.

## Continuation Context

Verify commands:

- Discover and execute the project test runner to validate integration contract tests against mocked external API responses.
- Discover and run the project type checker to verify that all external API client callers consume validated BaseModel attributes rather than raw dictionary keys.

Accept when:

- External API response payloads parse successfully into BaseModel instances and all unit and integration test suites pass without validation errors.
- Static type checking completes with zero diagnostic warnings across all modules consuming external API response models.

## Enforcement

- Verified by: Automated continuous integration checks executing static type analysis on client boundaries.
- Verified by: Peer code reviews verifying that new external API calls deserialize responses into BaseModel definitions.
- Violation handling: Pull requests containing raw dictionary traversal of external API responses are blocked from merging until typed models are introduced.
- Violation handling: Deprecation notices and remediation tasks logged for legacy integration endpoints violating contract boundaries.
- Exception process: Submit an architectural variance request detailing technical blockers preventing typed model adoption.
- Exception process: Obtain formal approval from the Integration Engineering Lead with an agreed remediation timeframe.
