---
version: 2
name: cross-cutting-workspace-package-resolution-configurati-df34
description: "Consolidation of pydantic-core into an in-tree monorepo workspace: Workspace Package Resolution Configurations Resolve Pydantic"
metadata:
  actual:
    adr_id: df349698-2948-4a91-860f-c34d8d938e36
    status: accepted
    candidate_group_id: 90847fed-5452-4c18-a173-cf00a2b96dfe
  scope:
    root: .
    paths:
      - .github/**/*
      - docs/**/*
      - tests/**/*
---

# Consolidation of pydantic-core into an in-tree monorepo workspace: Workspace Package Resolution Configurations Resolve Pydantic

Scope: applies to `.github/**/*`, `docs/**/*`, `tests/**/*`.

These rules are ALWAYS ACTIVE for:
- Repository workspace configuration files (pyproject.toml, uv.lock, Makefile).
- Continuous integration and documentation workflows (.github/workflows/*, build-docs.sh).
- Core testing and benchmark configurations (tests/pydantic_core, codspeed).

### Rules

- **R-DF349698-001** MUST: Workspace package resolution configurations MUST resolve pydantic-core directly from local repository workspace members.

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
