---
version: 2
name: cross-cutting-external-network-requests-executed-throu-c394
description: "BaseModel Schema Contracts for Public External API Integrations: External Network Requests Executed Through Post"
metadata:
  actual:
    adr_id: c3949ace-07b5-4da2-b87b-f682aea1bea3
    status: accepted
    candidate_group_id: 1c2f0756-b7d3-484f-b72e-51b4e7f92de3
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# BaseModel Schema Contracts for Public External API Integrations: External Network Requests Executed Through Post

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- External client boundaries communicating with public GraphQL APIs
- Data transformation routines converting external API responses into internal domain representations

### Rules

- **R-C3949ACE-001** MUST: External network requests executed through requests.post MUST specify explicit timeout thresholds configured via validated settings and pass structured query parameters.

### Verify

- Discover and execute the project test runner to validate integration contract tests against mocked external API responses.
- Discover and run the project type checker to verify that all external API client callers consume validated BaseModel attributes rather than raw dictionary keys.

**Accept when:**

- External API response payloads parse successfully into BaseModel instances and all unit and integration test suites pass without validation errors.
- Static type checking completes with zero diagnostic warnings across all modules consuming external API response models.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing static type analysis on client boundaries.
- Verified by: Peer code reviews verifying that new external API calls deserialize responses into BaseModel definitions.
- Violation handling: Pull requests containing raw dictionary traversal of external API responses are blocked from merging until typed models are introduced.
- Violation handling: Deprecation notices and remediation tasks logged for legacy integration endpoints violating contract boundaries.
- Exception process: Submit an architectural variance request detailing technical blockers preventing typed model adoption.
- Exception process: Obtain formal approval from the Integration Engineering Lead with an agreed remediation timeframe.
</enforcement>
