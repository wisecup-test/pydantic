---
version: 2
name: cross-cutting-developers-inspect-project-dependency-ma-f0c9
description: "Standard Library logging Adoption for Task Observability: Developers Inspect Project Dependency Manifest Authoritative"
metadata:
  actual:
    adr_id: f0c9be71-c436-4402-af18-78a078b00f1a
    status: accepted
    candidate_group_id: 09778bec-8a3e-4719-88ed-74804764f691
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Standard Library logging Adoption for Task Observability: Developers Inspect Project Dependency Manifest Authoritative

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Operational automation scripts that interact with external boundaries
- Workflow execution tasks requiring runtime diagnostics

### Rules

- **R-F0C9BE71-001** MUST: Developers MUST inspect the project dependency manifest and authoritative lock artifact to verify the active runtime environment before deploying automation dependencies.

### Verify

- Discover the project test runner from repository manifests and execute tests verifying error logging branches.
- Execute the repository linter and static analysis checks to verify standard logging usage across automation scripts.

**Accept when:**

- Static analysis confirms all external error handling paths invoke the logging module rather than unformatted print outputs.
- Automated tests confirm that configuration logging and boundary error handling execute without raising uncaught exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in continuous integration pipelines.
- Verified by: Peer code review for automation scripts and external integration handlers.
- Violation handling: Pull requests containing unhandled stream printing or missing error logging on external boundaries are blocked from merging.
- Exception process: Developers must document why standard logging is inappropriate in an architectural waiver reviewed and approved by the automation maintainers.
</enforcement>
