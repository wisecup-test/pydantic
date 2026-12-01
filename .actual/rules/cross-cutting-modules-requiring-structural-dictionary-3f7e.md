---
version: 2
name: cross-cutting-modules-requiring-structural-dictionary-3f7e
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

Scope: applies to `pydantic/v1/**`.

These rules are ALWAYS ACTIVE for:
- Core library modules defining structural configuration schemas, callable protocols, and dynamic model generators.
- Components performing runtime introspection on typed dictionary structures or functional type definitions.

### Rules

- **R-3F7EA610-001** MUST: Modules requiring structural dictionary specifications and runtime subtyping protocols MUST adopt typing_extensions constructs rather than runtime-variable standard typing primitives to guarantee consistent introspection semantics across heterogeneous runtime environments.

### Verify

- Discover the repository test execution configuration and run the test suite validating typed dictionary introspection and model configuration extraction.
- Discover the project static type analysis configuration and execute type checking against modules defining protocols and configuration dictionaries.
- Discover the repository dependency verification command to confirm the installed typing extension dependency exactly matches the resolved lock artifact.

**Accept when:**

- All tests verifying typed dictionary introspection and dynamic model generation pass without errors across all configured runtime targets.
- Static type analysis completes with zero diagnostics regarding protocol conformance and typed dictionary attribute access.
- The installed version of the typing extension library exactly matches the repository lock specification.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration workflows executing static type analysis and runtime compatibility suites.
- Verified by: Automated lint configurations verifying approved typing imports across core modules.
- Verified by: Peer review of pull requests modifying configuration schemas or model generation contracts.
- Violation handling: Automated checks fail if standard library typed dictionaries are introduced in model inheritance paths where field optionality must be preserved.
- Violation handling: Pull requests introducing mismatched typing imports or non-compliant protocol definitions are blocked from merging.
- Violation handling: Violating code must be refactored to use standard approved extension contracts prior to approval.
- Exception process: Exceptions require an architectural evaluation proving that standard typing primitives behave identically across all targeted execution environments for the given use case.
- Exception process: Documented approval must be recorded in the relevant pull request discussion and tracked in the architectural register.
</enforcement>
