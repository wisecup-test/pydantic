---
version: 2
name: cross-cutting-engineers-discover-project-manifest-insp-d1db
description: "PyO3 Garbage Collection Traversal Integration: Engineers Discover Project Manifest Inspect Repository"
metadata:
  actual:
    adr_id: d1db01ac-1cd0-4986-81d8-f321546c6494
    status: accepted
    candidate_group_id: 5a669ad4-5e2b-4a09-9015-38a8b961e8be
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# PyO3 Garbage Collection Traversal Integration: Engineers Discover Project Manifest Inspect Repository

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Native extension structures, serializers, and builder types holding references to foreign runtime objects.
- Core utility functions and type serializers exposing public contracts across the native boundary.

### Rules

- **R-D1DB01AC-001** MUST: Engineers MUST discover the project manifest and inspect the repository lock artifact to verify the exact resolved version of PyO3 prior to implementing native bindings.

### Verify

- Discover the native extension build and test orchestration scripts in the repository and execute the full test suite.
- Discover the static analysis and linter configuration files in the project workspace and execute the verification checks.
- Discover and run the cyclic garbage collection validation tests defined in the repository verification suite.

**Accept when:**

- All native test suites pass with zero memory leaks detected during cyclic garbage collection passes.
- Static analysis checks verify that all native types holding foreign references register valid traversal visitor implementations.
- All traversal visitor implementations propagate PyTraverseError without unhandled panics.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test runs executing cyclic garbage collection stress suites.
- Verified by: Peer code review auditing all newly added native structs holding foreign references for traversal implementation.
- Violation handling: Merge requests introducing native structures that retain foreign references without traversal implementations are blocked.
- Violation handling: Identified leaks or unvisited foreign references trigger high-priority corrective maintenance.
- Exception process: Exceptions must be submitted via architecture review with formal proof of cycle impossibility.
- Exception process: Approved exceptions must be explicitly documented within the native struct documentation block.
</enforcement>
