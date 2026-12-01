---
version: 2
name: 211b8d71-6d0b-4678-b8bb-ff9d95601a90-adoption-of-pydantic-v1-compatibility-module-for-legacy-validation-contracts-network-resource-descriptors-encapsulate-connection-properties
description: "Adoption of pydantic.v1 Compatibility Module for Legacy Validation Contracts: Network Resource Descriptors Encapsulate Connection Properties"
metadata:
  actual:
    adr_id: 211b8d71-6d0b-4678-b8bb-ff9d95601a90
    status: accepted
    candidate_group_id: 42166891-849f-429b-836c-db61cfe93d6e
  scope:
    root: .
    paths:
      - pydantic/v1/**
---

# Adoption of pydantic.v1 Compatibility Module for Legacy Validation Contracts: Network Resource Descriptors Encapsulate Connection Properties

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic/v1/**`

## Context

- Evolution of core data validation engines necessitates structural changes that risk breaking backward compatibility for downstream consumers.
- Preserving legacy validation schemas, decorator wrappers, and parsing protocols requires architectural containment to avoid polluting modern core APIs.
- Multiple subsystems including datetime parsing, network types, and function argument validation rely on legacy contract definitions and validators.
- Encapsulating legacy components within a dedicated module boundary provides a consistent migration path for external integrations.

## Problem Statement

The codebase requires maintaining backward compatibility for legacy schema definitions, argument validation decorators, network data structures, and datetime parsing routines without polluting modern core runtime architectures. Without an isolated module structure, legacy validation behavior, custom validators, and deprecated API contracts risk causing namespace collisions, increasing maintenance complexity, and degrading the evolution of core validation capabilities.

## Decision

- **R-211B8D71-001** MUST: Network resource descriptors MUST encapsulate connection properties through AnyUrl and structured Parts definitions rather than unvalidated string primitives.

## Policy Block

In scope:

- Modules implementing legacy validation protocols, decorator argument validation, network URL structures, or temporal string parsing within the compatibility boundary.

Out of scope:

- Greenfield modules and modernized validation implementations that do not require legacy compatibility guarantees.

## Rationale

- Isolating legacy contracts within the pydantic.v1 namespace preserves public contract stability for dependent systems while preventing legacy API creep into modern core logic.
- Co-locating DecoratorBaseModel, AnyUrl, and datetime parsing logic ensures uniform error handling and validation behavior across all compatibility endpoints.
- Restricting backward-compatibility concerns to an encapsulated module reduces cognitive overhead for maintainers working on newer architecture components.

## Consequences

Positive:

- Guarantees unbroken compatibility for existing integrations dependent on legacy validation and decorator semantics.
- Provides clear architectural separation between legacy compatibility protocols and modern core components.
- Centralizes legacy parsing and validation rules, facilitating targeted maintenance and predictable deprecation lifecycles.

Negative:

- Increases repository maintenance surface area by carrying parallel validation pipelines.
- Requires ongoing vigilance to prevent cross-namespace leakage between compatibility modules and modern core routines.

## Alternatives

- In-place inline backward compatibility shims distributed across all core packages (rejected)
  Rejected because: Sprawls legacy edge-case handling throughout modern modules, increasing complexity and risking regression in modern workflows
  When valid: Valid when API changes between major revisions are trivial and do not involve structural redesigns
- Hard deprecation and immediate removal of legacy validation interfaces (rejected)
  Rejected because: Forces breaking changes on external consumers and prevents gradual migration to modernized validation patterns
  When valid: Valid in private internal microservices where all consumers can be updated simultaneously

## Risks

- Accidental drift between legacy compatibility parsing behavior and established historical contracts
  Mitigation: Maintain dedicated automated regression test suites verifying compatibility module interfaces against historical test fixtures
  Owner: engineering team
- Circular dependencies or coupling between the compatibility namespace and active core packages
  Mitigation: Enforce strict dependency boundaries and import analysis during integration checks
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
- Ensure all re-exports in the compatibility package maintain identical signature contracts and error types as originally specified.
- When extending argument validation decorators, ensure positional-only and keyword argument checkers preserve standard exception hierarchy conventions.

## Continuation Context

Verify commands:

- Discover the project test runner from repository manifests and execute the test suite covering the compatibility module.
- Discover the repository type checker and execute validation across the compatibility module namespace.

Accept when:

- All compatibility test suites targeting the module namespace execute successfully with zero failures.
- Static type analysis passes without interface signature violations across the compatibility public contracts.

## Enforcement

- Verified by: Automated continuous integration pipelines running test suites across compatibility modules
- Verified by: Mandatory architectural peer review on all modifications touching the compatibility namespace
- Violation handling: Pull requests violating compatibility isolation or introducing unauthorized imports will be blocked from merging
- Violation handling: Defects in legacy contract parsing will be prioritized for regression remediation
- Exception process: Exceptions require documented justification submitted to and approved by core architectural maintainers
