---
version: 2
name: a7f6ed43-2596-43a0-adc7-3d0e2bbb9c97-adoption-of-pydantic-v1-module-architecture-for-configuration-management-and-function-validation-configuration-definitions-requiring-795843cbba2b90ac
description: "Adoption of pydantic.v1 Module Architecture for Configuration Management and Function Validation: Configuration Definitions Requiring Environment Variable Secret"
metadata:
  actual:
    adr_id: a7f6ed43-2596-43a0-adc7-3d0e2bbb9c97
    status: accepted
    candidate_group_id: e70c69e0-422a-4817-8ede-a632a7e8852d
  scope:
    root: .
    paths:
      - pydantic/v1/**
---

# Adoption of pydantic.v1 Module Architecture for Configuration Management and Function Validation: Configuration Definitions Requiring Environment Variable Secret

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic/v1/**`

## Context

- The codebase requires consistent runtime validation of external environment configuration, credentials, and complex input types across operational boundaries.
- Ad-hoc parsing of process environment variables and unvalidated function arguments introduced risks of type coercion errors, silent failures, and configuration drift across deployment environments.
- The pydantic.v1 module library provides unified declarative abstractions combining BaseModel validation mechanics with BaseSettings source customization and validate_arguments function inspection.

## Problem Statement

Managing distributed configuration across environment variables, secrets directories, and application initialization arguments requires a unified, validated schema mechanism. Without a standardized runtime validation and configuration framework, individual modules implement divergent parsing strategies, leading to fragile type conversions, inconsistent failure modes, and security exposures when handling untrusted runtime inputs.

## Decision

- **R-A7F6ED43-001** MUST: Configuration definitions requiring environment variable, secret, or initialization parameter extraction MUST inherit from BaseSettings and configure field metadata through an internal Config class deriving from BaseConfig.

## Policy Block

In scope:

- Runtime configuration models ingesting parameters from process environments, initialization keyword arguments, or secrets stores.
- Public and boundary callable functions requiring runtime type contract validation on arguments.

Out of scope:

- Internal computational routines where argument validation occurs upstream at boundary ingress.
- Lightweight data transfer objects that do not interface with external environment sources or untrusted callers.

Exceptions:

- **EXC-20-001** Legacy integration points require accepting arbitrary extra configuration attributes
  Approval: Architecture review board approval
  Documentation: Documented rationale in the model configuration declaration

## Rationale

- Adopting the pydantic.v1 module architecture establishes a single declarative paradigm for both environment configuration decoding and function parameter enforcement, minimizing bespoke boilerplate.
- The BaseSettings source customization pipeline enables strict, deterministic precedence ordering across initialization parameters, environment variables, and filesystem secrets.
- The validate_arguments decorator wraps functions with DecoratorBaseModel schemas, providing automated type coercion and structural error reporting without manual signature assertions.

## Consequences

Positive:

- Provides deterministic, type-checked configuration ingestion with extensible source precedence through customise_sources.
- Eliminates repetitive validation boilerplate across callable interfaces by leveraging DecoratorBaseModel and automated argument introspection.
- Enforces strict input validation and early failure at process startup when configuration parameters or secrets are invalid or missing.

Negative:

- Introduces runtime execution overhead during initial model instantiation, reflection, and argument schema validation.
- Increases memory footprint for decorated functions due to wrapper layers and dynamic model creation.
- Requires developers to adhere strictly to declarative schema conventions and configuration metaclass behaviors.

## Alternatives

- Manual environment variable parsing and bespoke type coercion routines (rejected)
  Rejected because: Lacks centralized schema validation, produces duplicated error-handling logic, and increases the likelihood of configuration drift across deployments.
  When valid: Lightweight scripts requiring zero external dependencies and having single-variable configuration needs.
- Standard library dataclasses with manual validation hooks (rejected)
  Rejected because: Does not provide built-in multi-source settings extraction, environment variable parsing, or automated callable argument validation decorators.
  When valid: Internal data structures where configuration ingestion and runtime type coercion are handled by an external framework.

## Risks

- Metaclass and schema validation overhead during startup or frequent function invocations
  Mitigation: Confine validate_arguments to interface boundaries rather than high-frequency inner computational loops, and cache configuration model instances.
  Owner: Engineering team
- Dependency version drift leading to discrepancies between expected and runtime configuration behaviors
  Mitigation: Strictly enforce lock artifact version verification and automated test suite validation prior to deployment.
  Owner: Engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Define configuration structures by subclassing BaseSettings and overriding customise_sources to define explicit precedence across initialization arguments, environment inputs, and file secrets.
- Apply validate_arguments selectively to public boundary functions and ensure custom validators declare explicit argument check flags.

## Continuation Context

Verify commands:

- Discover and run the repository test validation suites to confirm all configuration loading and decorated function executions satisfy expected schemas.
- Execute the repository static type and lint verification workflows to verify model definitions and decorator usages adhere to typing standards.

Accept when:

- All configuration definitions derive from BaseSettings and pass integration tests across mock environment and secret sources.
- All callable interfaces decorated with validate_arguments successfully enforce runtime parameter contracts and reject invalid inputs.
- Repository verification and test pipelines execute with zero failures or configuration warnings.

## Enforcement

- Verified by: Continuous integration test suite executions verifying configuration loading and parameter validation behavior.
- Verified by: Pull request architectural code reviews inspecting model definitions and decorator usage.
- Violation handling: Continuous integration pipeline failure upon unvalidated configuration parsing or schema violations.
- Violation handling: Rejection of pull requests introducing manual environment variable parsing or bypassing schema validation.
- Exception process: Formal review submission to the engineering architecture team detailing specific technical constraints requiring an exception.
