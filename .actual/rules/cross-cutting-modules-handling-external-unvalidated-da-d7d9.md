---
version: 2
name: cross-cutting-modules-handling-external-unvalidated-da-d7d9
description: "Adoption of ahash for High-Performance Set Collections: Modules Handling External Unvalidated Data Streams"
metadata:
  actual:
    adr_id: d7d9b2f6-9934-45b0-98e4-9d87344dd5e9
    status: accepted
    candidate_group_id: 9f58a6dc-c1c9-4cbc-af4b-f6f439b09ba1
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of ahash for High-Performance Set Collections: Modules Handling External Unvalidated Data Streams

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal validation argument evaluation routines.
- Serialization key and index filtering routines.
- In-memory membership lookup sets in core processing pipelines.

### Rules

- **R-D7D9B2F6-001** MAY: Modules handling external unvalidated data streams MAY employ alternative hashing mechanisms if algorithmic complexity attack protection is explicitly warranted.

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
