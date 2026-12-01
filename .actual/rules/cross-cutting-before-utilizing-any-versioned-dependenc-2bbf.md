---
version: 2
name: cross-cutting-before-utilizing-any-versioned-dependenc-2bbf
description: "BaseModel Hierarchical Data Access and Identity Extraction: Before Utilizing Any Versioned Dependency Providing"
metadata:
  actual:
    adr_id: 2bbf000d-0f07-4da3-8876-e5f1337e4abe
    status: accepted
    candidate_group_id: 1036cf78-fcab-4df1-841d-cc4ac1d35ea7
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# BaseModel Hierarchical Data Access and Identity Extraction: Before Utilizing Any Versioned Dependency Providing

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Automation scripts and services querying external hierarchical APIs and extracting contributor identity data.
- Modules defining schemas for nested discussion, comment, and review payloads.

### Rules

- **R-2BBF000D-001** MUST: Before utilizing any versioned dependency providing data modeling capabilities, consumers MUST discover the project dependency lock artifact and verify the exact resolved version.

### Verify

- Discover the repository test runner from the root configuration files and execute tests targeting schema validation and data extraction modules.
- Identify the repository type checker and static analysis commands from the project configuration and execute them across workflow scripts.

**Accept when:**

- All data access models parse external response structures and pass type verification without runtime schema validation errors.
- Extraction routines correctly aggregate unique entity logins without encountering missing attribute failures on nullable author fields.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and type checking in continuous integration pipelines.
- Verified by: Peer code review verifying model definitions accompany external query handlers.
- Violation handling: Direct dictionary indexing on external payloads is flagged and blocked during pull request review.
- Exception process: Exceptions require documented justification demonstrating performance bottlenecks, reviewed and approved by the lead engineer.
</enforcement>
