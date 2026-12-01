---
version: 2
name: cross-cutting-core-argument-validation-serialization-f-bfb9
description: "Adoption of ahash for High-Performance Set Collections: Core Argument Validation Serialization Filtering Modules"
metadata:
  actual:
    adr_id: bfb9034c-5feb-4678-a345-6599508bf302
    status: accepted
    candidate_group_id: 9f58a6dc-c1c9-4cbc-af4b-f6f439b09ba1
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of ahash for High-Performance Set Collections: Core Argument Validation Serialization Filtering Modules

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal validation argument evaluation routines.
- Serialization key and index filtering routines.
- In-memory membership lookup sets in core processing pipelines.

### Rules

- **R-BFB9034C-001** MUST: Core argument validation and serialization filtering modules MUST use ahash::AHashSet for all internal set-based membership lookups.

### Verify

- Discover the project build and test orchestration commands from repository configuration and execute the complete test suite to verify collection compatibility.
- Discover the repository static analysis and linting verification directives and execute them to ensure no unapproved collection types are introduced in validation paths.
- Inspect the project lock artifact to confirm the resolved dependency version matches documented security and architectural constraints.

**Accept when:**

- The project test suite executes successfully with all validator and serialization filtering assertions passing.
- Static analysis checks pass without reporting unapproved collection usage or lint violations.
- Dependency resolution confirms that collection types resolve strictly to the pinned dependency version in the lock artifact.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline execution of unit, integration, and lint verification suites.
- Verified by: Peer code review mandatory checks on all modifications to validator and serializer modules.
- Violation handling: Automated pipeline rejection on build failures, static analysis errors, or unapproved dependency introductions.
- Violation handling: Pull request blocking until non-compliant collection types are replaced with ahash::AHashSet.
- Exception process: Submit an architectural exception request detailing the necessity for alternative hashing, along with a security review and mitigation plan, to the lead maintainers.
</enforcement>
