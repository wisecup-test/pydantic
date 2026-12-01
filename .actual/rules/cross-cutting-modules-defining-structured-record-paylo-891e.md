---
version: 2
name: cross-cutting-modules-defining-structured-record-paylo-891e
description: "typing Module Contract Adoption in Documentation Plugins: Modules Defining Structured Record Payloads Declare"
metadata:
  actual:
    adr_id: 891ead18-6868-45dd-84ab-b68bba9be008
    status: accepted
    candidate_group_id: f4cb3abd-3b5f-4260-bbcd-a4959bdd63cc
  scope:
    root: .
    paths:
      - docs/plugins/**
---

# typing Module Contract Adoption in Documentation Plugins: Modules Defining Structured Record Payloads Declare

Scope: applies to `docs/plugins/**`.

These rules are ALWAYS ACTIVE for:
- Documentation plugin modules and content generation utilities that define data structures or public contract interfaces.
- Build scripts transforming document AST or tabular structures.

### Rules

- **R-891EAD18-001** MUST: Modules defining structured record payloads MUST declare typed schemas using TypedDict with explicit field types rather than untyped mappings.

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
