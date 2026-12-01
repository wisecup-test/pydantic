---
version: 2
name: cross-cutting-developers-not-introduce-unmanaged-third-a139
description: "typing Module Contract Adoption in Documentation Plugins: Developers Not Introduce Unmanaged Third Party"
metadata:
  actual:
    adr_id: a1395185-03ec-4ac2-afaf-52c320f3b8f7
    status: accepted
    candidate_group_id: f4cb3abd-3b5f-4260-bbcd-a4959bdd63cc
  scope:
    root: .
    paths:
      - docs/plugins/**
---

# typing Module Contract Adoption in Documentation Plugins: Developers Not Introduce Unmanaged Third Party

Scope: applies to `docs/plugins/**`.

These rules are ALWAYS ACTIVE for:
- Documentation plugin modules and content generation utilities that define data structures or public contract interfaces.
- Build scripts transforming document AST or tabular structures.

### Rules

- **R-A1395185-001** MUST_NOT: Developers MUST_NOT introduce unmanaged third-party dependencies when standard library modules provide sufficient functional coverage.

### Verify

- Discover the project test runner and static analysis scripts from repository configuration and execute type verification across plugin modules.
- Discover the repository build script to verify documentation generation passes without contract or schema errors.

**Accept when:**

- Static type checking completes with zero type errors across all documentation plugin modules.
- Documentation generation builds succeed without missing attribute errors or schema contract violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static type analysis pipelines.
- Verified by: Peer code review verification of new plugin contracts and schema definitions.
- Violation handling: Pull requests with untyped plugin interfaces or failing type checks are blocked from merging.
- Violation handling: Unvalidated external client calls must be refactored to conform to typed interface contracts.
- Exception process: Exceptions must be requested via pull request review with approval from engineering leadership and documented justification.
</enforcement>
