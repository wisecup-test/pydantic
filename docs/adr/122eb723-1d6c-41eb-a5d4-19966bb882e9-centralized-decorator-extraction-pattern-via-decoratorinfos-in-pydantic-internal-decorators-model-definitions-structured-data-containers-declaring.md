---
version: 2
name: 122eb723-1d6c-41eb-a5d4-19966bb882e9-centralized-decorator-extraction-pattern-via-decoratorinfos-in-pydantic-internal-decorators-model-definitions-structured-data-containers-declaring
description: "Centralized Decorator Extraction Pattern via DecoratorInfos in pydantic._internal._decorators: Model Definitions Structured Data Containers Declaring"
metadata:
  actual:
    adr_id: 122eb723-1d6c-41eb-a5d4-19966bb882e9
    status: accepted
    candidate_group_id: 2925b758-6795-40cf-bccc-4fce641237fb
  scope:
    root: .
    paths:
      - pydantic/**
---

# Centralized Decorator Extraction Pattern via DecoratorInfos in pydantic._internal._decorators: Model Definitions Structured Data Containers Declaring

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic/**`

## Context

- Model construction and schema generation require extracting metadata from user-defined decorators such as validators, serializers, and computed properties across diverse type definitions.
- Direct, ad-hoc inspection of class namespaces across inheritance hierarchies causes redundant method resolution traversal and inconsistent handling of descriptor proxies.
- Centralizing decorator parsing into dedicated builder routines provides a single point of truth for collecting, validating, and binding decorator metadata before schema generation.

## Problem Statement

Without a unified mechanism for decorator discovery and binding, model metaclasses and schema generators must duplicate descriptor unwrapping, method resolution traversal, and wrapper proxying across disparate container types. This duplication risks inconsistent validator application, memory leaks from improper descriptor references, and unhandled collisions when subclass definitions override decorated parent methods.

## Decision

- **R-122EB723-001** MUST: All model definitions and structured data containers declaring validators, serializers, or computed properties MUST extract and assemble decorator metadata exclusively through DecoratorInfos.build rather than introspecting class namespaces or method dictionaries directly.

## Policy Block

In scope:

- Model construction workflows utilizing ModelMetaclass to build validated classes
- Schema generation operations processing dataclasses, typed dictionaries, and custom record classes
- Descriptor proxy management for methods wrapped with validators, serializers, and computed fields

Out of scope:

- Primitive type validation and untyped data structures that do not participate in class-level decorator extraction
- Runtime instance serialization passes operating after class compilation and core schema construction

Exceptions:

- **EXC-39-001** Direct attribute inspection is required for bootstrapping internal base types before the decorator extraction subsystem is loaded
  Approval: Architecture review approval
  Documentation: Document the bootstrap exception in the model metaclass initialization comments

## Rationale

- Routing decorator extraction through DecoratorInfos.build ensures consistent collection of validator, serializer, and computed field metadata across standard models, dataclasses, and typed dictionaries.
- Encapsulating decorator extraction inside builder and proxy primitives isolates descriptor binding and unwrap logic from the downstream schema compiler.
- Enforcing descriptor replacement flags during class construction guarantees that wrapped methods remain callable during introspection while preserving original function signatures.

## Consequences

Positive:

- Eliminates duplicate decorator discovery code across model metaclasses and schema generation subsystems.
- Ensures consistent inheritance and descriptor resolution semantics across standard models, dataclasses, and typed dictionaries.
- Provides early detection and warnings for unintentional decorator overrides during class definition.

Negative:

- Adds an extra compilation pass during class definition to inspect namespaces and build decorator metadata structures.
- Requires custom descriptor proxies that introduce additional indirection when accessing decorated class attributes.

## Alternatives

- Ad-hoc inspection of class dictionaries and annotations during core schema generation (rejected)
  Rejected because: Scattering class dictionary inspection leads to duplicate traversal logic, inconsistent descriptor handling, and missed validator definitions across subclasses
  When valid: Minimal validation libraries with flat data models and no inheritance or descriptor support
- Eager method wrapping at decorator invocation time without intermediate metadata descriptors (rejected)
  Rejected because: Precludes deferred schema generation and prevents inspection of validator configurations across generic parameterization
  When valid: Simple function-level decorators that execute synchronously without class-level configuration

## Risks

- Descriptor proxy indirection might obscure underlying callable attributes during reflection or static analysis.
  Mitigation: Implement transparent attribute forwarding and unwrap helper utilities on descriptor proxy classes.
  Owner: Architecture Team
- Performance overhead from decorator collection and method resolution inspection during high-frequency dynamic class creation.
  Mitigation: Cache decorator metadata on class definitions and provide deferred build flags for model configuration.
  Owner: Core Framework Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure that descriptor proxies properly implement protocol methods to forward descriptor binding and unwrap calls transparently.
- Configure decorator collection builders to maintain weak references or explicit parent namespace bindings to prevent circular references between classes and decorators.

## Continuation Context

Verify commands:

- Discover the test runner configuration and execute the test suite covering decorator collection and model construction.
- Discover the static analysis tool configuration and verify type checking and linting pass without errors.

Accept when:

- All unit and integration tests covering model construction, decorator extraction, and schema generation pass successfully.
- Static analysis validates descriptor proxy types and decorator builder signatures across all supported data container types.

## Enforcement

- Verified by: Automated test suites in continuous integration validating decorator collection and schema generation behavior
- Verified by: Static typing and linting checks in continuous integration pipelines
- Verified by: Peer code review for changes affecting model metaclasses, schema generation, or decorator extraction modules
- Violation handling: Pull requests bypassing the decorator extraction builder or directly introspecting method dictionaries will be blocked in code review.
- Violation handling: Test failures resulting from invalid decorator extraction or unhandled descriptor proxying must be resolved prior to merging.
- Exception process: Exceptions for low-level internal bootstrapping must be submitted via an architecture review issue and approved by the core engineering maintainers.
