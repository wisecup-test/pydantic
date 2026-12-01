---
version: 2
name: cross-cutting-automated-continuous-integration-suites-707b
description: "Consolidation of pydantic-core into an in-tree monorepo workspace: Automated Continuous Integration Suites Execute Tests"
metadata:
  actual:
    adr_id: 707bc2bb-6515-4ddb-8c66-b67ca3fc296d
    status: accepted
    candidate_group_id: 90847fed-5452-4c18-a173-cf00a2b96dfe
  scope:
    root: .
    paths:
      - .github/**/*
      - docs/**/*
      - tests/**/*
---

# Consolidation of pydantic-core into an in-tree monorepo workspace: Automated Continuous Integration Suites Execute Tests

Scope: applies to `.github/**/*`, `docs/**/*`, `tests/**/*`.

These rules are ALWAYS ACTIVE for:
- Repository workspace configuration files (pyproject.toml, uv.lock, Makefile).
- Continuous integration and documentation workflows (.github/workflows/*, build-docs.sh).
- Core testing and benchmark configurations (tests/pydantic_core, codspeed).

### Rules

- **R-707BC2BB-001** MUST: Automated continuous integration suites MUST execute tests, benchmarks, and coverage checks jointly across Pydantic and in-tree pydantic-core components.

### Verify

- Discover and execute workspace dependency resolution commands to confirm in-tree source binding for all workspace members.
- Discover and run the joint test suite, documentation build, and benchmark execution scripts across workspace components.

**Accept when:**

- Workspace tooling resolves pydantic-core locally without network fetch from external package registries.
- CI pipelines pass all validation, documentation, benchmark, and coverage steps against in-tree sources.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: CI workflow configurations verifying that workspace resolution loads local pydantic-core sources.
- Verified by: Linting and build check passes across pyproject.toml and uv.lock ensuring in-tree workspace membership.
- Verified by: Pull request reviews verifying joint test execution and workspace compliance.
- Violation handling: CI job failure if external pydantic-core packages are pulled instead of in-tree sources.
- Violation handling: PR rejection when PRs attempt to pin external pydantic-core releases for internal development runs.
- Exception process: Submit an architectural review request to Core Maintainers specifying rationale for external packaging overrides.
</enforcement>
