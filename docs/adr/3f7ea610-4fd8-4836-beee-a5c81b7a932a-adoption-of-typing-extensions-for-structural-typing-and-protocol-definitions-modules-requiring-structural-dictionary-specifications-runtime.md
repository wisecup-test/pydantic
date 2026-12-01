---
version: 2
name: 3f7ea610-4fd8-4836-beee-a5c81b7a932a-adoption-of-typing-extensions-for-structural-typing-and-protocol-definitions-modules-requiring-structural-dictionary-specifications-runtime
description: "Adoption of typing_extensions for Structural Typing and Protocol Definitions: Modules Requiring Structural Dictionary Specifications Runtime"
metadata:
  actual:
    adr_id: 3f7ea610-4fd8-4836-beee-a5c81b7a932a
    status: accepted
    candidate_group_id: 19111824-d2dc-4ce7-9c9d-c0db019c4477
  scope:
    root: .
    paths:
      - pydantic/v1/**
---

# Adoption of typing_extensions for Structural Typing and Protocol Definitions: Modules Requiring Structural Dictionary Specifications Runtime

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic/v1/**`

## Context

- The codebase requires robust structural subtyping and configuration modeling that operates consistently across multiple runtime environments.
- Standard library typing mechanisms exhibit divergence across runtime implementations, particularly in how subclassed typed dictionaries represent required versus optional fields.
- Dynamic model generation routines depend on deterministic introspection of typed dictionary annotations and callable protocol signatures to construct validation models.
- Adopting a standardized typing extension library ensures that advanced structural typing primitives remain available and functionally uniform across all supported execution targets.

## Problem Statement

Discrepancies in runtime typing support create instability when dynamically generating models from typed dictionaries and defining complex configuration protocols. Standard library typing implementations do not uniformly differentiate required and optional fields upon inheritance across disparate runtime environments, which risks silent schema validation failures or erroneous field requirement tagging. A uniform structural typing and protocol contract is required to ensure deterministic runtime schema synthesis and consistent configuration typing.

## Decision

- **R-3F7EA610-001** MUST: Modules requiring structural dictionary specifications and runtime subtyping protocols MUST adopt typing_extensions constructs rather than runtime-variable standard typing primitives to guarantee consistent introspection semantics across heterogeneous runtime environments.

## Policy Block

In scope:

- Core library modules defining structural configuration schemas, callable protocols, and dynamic model generators.
- Components performing runtime introspection on typed dictionary structures or functional type definitions.

Out of scope:

- Plain domain data classes and standard exception classes that do not require structural subtyping or optional field introspection.
- Self-contained modules utilizing basic built-in scalar types without complex structural inheritance.

## Rationale

- Adopting typing_extensions provides consistent access to structural subtyping constructs across varying runtime targets without relying on inconsistent standard library typing behaviors.
- Enforcing TypedDict with total set to false for configuration classes like ConfigDict allows clean declaration of optional configuration attributes while maintaining strict static typing contracts.
- Utilizing Protocol with overload signatures for callable hooks enables type checkers and consumers to validate polymorphic callback contracts without runtime inheritance coupling.
- Centralizing typing introspection through dedicated helper contracts prevents runtime-specific typing bugs during automated schema and model synthesis.

## Consequences

Positive:

- Guarantees deterministic differentiation of required and optional fields across all supported execution environments.
- Enables rich static type inspection and IDE autocompletion for complex model configuration options via typed dictionary structures.
- Decouples schema customization hooks from concrete class hierarchies by leveraging structural subtyping protocols.

Negative:

- Introduces an external dependency that must be continuously synchronized and tracked in project lock artifacts.
- Requires developers to adhere strictly to extension imports rather than interchangeably using standard library typing primitives.

## Alternatives

- Rely exclusively on standard library typing module without external extensions (rejected)
  Rejected because: Standard library typing constructs exhibit inconsistent behavior across runtime releases, specifically failing to reliably distinguish required from optional fields when typed dictionaries are subclassed.
  When valid: Only when the project targets a single immutable runtime environment with guaranteed uniform typing semantics across all deployments.
- Implement ad-hoc custom dictionary wrappers instead of typed dictionaries (rejected)
  Rejected because: Custom dictionary wrappers forfeit native integration with static type checkers and automated introspection routines, drastically increasing maintenance complexity for configuration schemas.
  When valid: When static type analysis is not required and configuration parsing is entirely dynamic without schema guarantees.

## Risks

- Developers may accidentally import standard library typing primitives instead of the extension module, reintroducing runtime variance.
  Mitigation: Enforce static analysis lint rules and centralized re-export modules to detect and prohibit unapproved standard typing imports.
  Owner: Core Architecture Team
- Upstream changes in the typing extension library could alter typing protocol resolution or runtime introspection behaviors.
  Mitigation: Pin resolved dependency versions using lock artifacts and validate structural typing behaviors across automated integration suites.
  Owner: Core Architecture Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Configure model options using ConfigDict derived from TypedDict with total set to false, defining all permissible configuration keys with explicit type annotations.
- When declaring callable customization interfaces such as schema modification callables, declare a class inheriting from Protocol with overloaded call methods representing supported invocation signatures.

## Continuation Context

Verify commands:

- Discover the repository test execution configuration and run the test suite validating typed dictionary introspection and model configuration extraction.
- Discover the project static type analysis configuration and execute type checking against modules defining protocols and configuration dictionaries.
- Discover the repository dependency verification command to confirm the installed typing extension dependency exactly matches the resolved lock artifact.

Accept when:

- All tests verifying typed dictionary introspection and dynamic model generation pass without errors across all configured runtime targets.
- Static type analysis completes with zero diagnostics regarding protocol conformance and typed dictionary attribute access.
- The installed version of the typing extension library exactly matches the repository lock specification.

## Enforcement

- Verified by: Continuous integration workflows executing static type analysis and runtime compatibility suites.
- Verified by: Automated lint configurations verifying approved typing imports across core modules.
- Verified by: Peer review of pull requests modifying configuration schemas or model generation contracts.
- Violation handling: Automated checks fail if standard library typed dictionaries are introduced in model inheritance paths where field optionality must be preserved.
- Violation handling: Pull requests introducing mismatched typing imports or non-compliant protocol definitions are blocked from merging.
- Violation handling: Violating code must be refactored to use standard approved extension contracts prior to approval.
- Exception process: Exceptions require an architectural evaluation proving that standard typing primitives behave identically across all targeted execution environments for the given use case.
- Exception process: Documented approval must be recorded in the relevant pull request discussion and tracked in the architectural register.
