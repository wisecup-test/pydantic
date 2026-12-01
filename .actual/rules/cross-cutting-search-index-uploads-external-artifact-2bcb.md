---
version: 2
name: cross-cutting-search-index-uploads-external-artifact-2bcb
description: "mkdocs.plugin Lifecycle Hook Architecture for Documentation Plugins: Search Index Uploads External Artifact Distribution"
metadata:
  actual:
    adr_id: 2bcbe2e4-c218-4cdf-a1a1-c5fd86f2f5e2
    status: accepted
    candidate_group_id: 720fa6bb-78f9-4b7c-a9be-baa9a1159049
  scope:
    root: .
    paths:
      - docs/plugins/**
---

# mkdocs.plugin Lifecycle Hook Architecture for Documentation Plugins: Search Index Uploads External Artifact Distribution

Scope: applies to `docs/plugins/**`.

These rules are ALWAYS ACTIVE for:
- All custom documentation plugin modules that modify markdown sources, transform rendered page markup, or publish external artifacts during site generation.

### Rules

- **R-2BCBE2E4-001** MUST: Search index uploads and external artifact distribution MUST execute within the on_post_build hook handler and MUST verify operational environment flags before initiating external network dispatch.

### Verify

- Discover and run the repository test suite configured for documentation build plugins.
- Discover and run the project type checker and linter across all plugin modules to verify lifecycle contract compliance.

**Accept when:**

- All documentation plugin lifecycle test suites execute without failure.
- Plugin type signatures and lifecycle hook parameters satisfy all static type checking constraints.
- Documentation generation completes successfully with expected transformed outputs and verified search index payloads.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration build validation verifying plugin lifecycle hook execution during documentation generation.
- Verified by: Automated static analysis and type checking across documentation plugin modules.
- Verified by: Peer code review for all new documentation extension plugins.
- Violation handling: Build pipeline termination via raised plugin exceptions on unhandled lifecycle failures or misconfigurations.
- Violation handling: Rejection of pull requests introducing documentation plugins that bypass established lifecycle contracts.
- Exception process: Submit an architectural review request outlining why standard lifecycle hooks cannot support the documentation transformation requirements.
- Exception process: Receive approval from the documentation infrastructure lead and provide documented validation demonstrating no regression in build stability.
</enforcement>
