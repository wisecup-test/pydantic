---
version: 2
name: cross-cutting-operational-scripts-log-initialized-conf-fc9e
description: "Standard Library logging Adoption for Task Observability: Operational Scripts Log Initialized Configuration States"
metadata:
  actual:
    adr_id: fc9e0cd5-deed-4e82-afc2-41228de60924
    status: accepted
    candidate_group_id: 09778bec-8a3e-4719-88ed-74804764f691
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Standard Library logging Adoption for Task Observability: Operational Scripts Log Initialized Configuration States

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Operational automation scripts that interact with external boundaries
- Workflow execution tasks requiring runtime diagnostics

### Rules

- **R-FC9E0CD5-001** MUST: Operational scripts MUST log initialized configuration states at the logging.info level prior to invoking external client boundaries.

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
