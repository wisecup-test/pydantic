---
version: 2
name: cross-cutting-before-implementing-consuming-versioned-9a1c
description: "Centralized Decorator Extraction Pattern via DecoratorInfos in pydantic._internal._decorators: Before Implementing Consuming Versioned Dependencies Consumer"
metadata:
  actual:
    adr_id: 9a1c66cb-fd0c-47cc-b177-70d36dc64af3
    status: accepted
    candidate_group_id: 2925b758-6795-40cf-bccc-4fce641237fb
  scope:
    root: .
    paths:
      - pydantic/**
---

# Centralized Decorator Extraction Pattern via DecoratorInfos in pydantic._internal._decorators: Before Implementing Consuming Versioned Dependencies Consumer

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Model construction workflows utilizing ModelMetaclass to build validated classes
- Schema generation operations processing dataclasses, typed dictionaries, and custom record classes
- Descriptor proxy management for methods wrapped with validators, serializers, and computed fields

### Rules

- **R-9A1C66CB-001** MUST: Before implementing or consuming versioned dependencies, the consumer MUST inspect the repository lock artifact to determine and verify the exact resolved version.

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
