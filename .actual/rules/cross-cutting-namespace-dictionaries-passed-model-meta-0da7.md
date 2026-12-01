---
version: 2
name: cross-cutting-namespace-dictionaries-passed-model-meta-0da7
description: "Centralized Decorator Extraction Pattern via DecoratorInfos in pydantic._internal._decorators: Namespace Dictionaries Passed Model Metaclasses Capture"
metadata:
  actual:
    adr_id: 0da7830b-7468-4c1d-ae1b-ad0dd847913f
    status: accepted
    candidate_group_id: 2925b758-6795-40cf-bccc-4fce641237fb
  scope:
    root: .
    paths:
      - pydantic/**
---

# Centralized Decorator Extraction Pattern via DecoratorInfos in pydantic._internal._decorators: Namespace Dictionaries Passed Model Metaclasses Capture

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Model construction workflows utilizing ModelMetaclass to build validated classes
- Schema generation operations processing dataclasses, typed dictionaries, and custom record classes
- Descriptor proxy management for methods wrapped with validators, serializers, and computed fields

### Rules

- **R-0DA7830B-001** MUST: Namespace dictionaries passed to model metaclasses MUST capture descriptor assignment through dedicated namespace wrappers to emit warnings when attribute assignment overrides an active decorator.

### Verify

- Discover the test runner configuration and execute the test suite covering decorator collection and model construction.
- Discover the static analysis tool configuration and verify type checking and linting pass without errors.

**Accept when:**

- All unit and integration tests covering model construction, decorator extraction, and schema generation pass successfully.
- Static analysis validates descriptor proxy types and decorator builder signatures across all supported data container types.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites in continuous integration validating decorator collection and schema generation behavior
- Verified by: Static typing and linting checks in continuous integration pipelines
- Verified by: Peer code review for changes affecting model metaclasses, schema generation, or decorator extraction modules
- Violation handling: Pull requests bypassing the decorator extraction builder or directly introspecting method dictionaries will be blocked in code review.
- Violation handling: Test failures resulting from invalid decorator extraction or unhandled descriptor proxying must be resolved prior to merging.
- Exception process: Exceptions for low-level internal bootstrapping must be submitted via an architecture review issue and approved by the core engineering maintainers.
</enforcement>
