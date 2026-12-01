---
version: 2
name: cross-cutting-engineers-discover-repository-dependency-ad20
description: "dataclasses Module Adoption and Protocol Integration via PydanticDataclass: Engineers Discover Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: ad202a75-7e09-4b0a-ac9b-ca052d3abb78
    status: accepted
    candidate_group_id: bfff1242-4ce9-4af7-b0d1-09c0efa73141
  scope:
    root: .
---

# dataclasses Module Adoption and Protocol Integration via PydanticDataclass: Engineers Discover Repository Dependency Manifest Lock

Scope: applies to `**/*`.

These rules are ALWAYS ACTIVE for:
- Components defining, decorating, or introspecting structured data representations conforming to dataclass conventions.
- Internal utilities that compile validation schemas, serialization protocols, or dynamic function signatures for structured types.

### Rules

- **R-AD202A75-001** MUST: Engineers MUST discover the repository dependency manifest and lock resolution artifact to verify the runtime environment supports the targeted dataclasses module interfaces before introducing or modifying protocol contracts.

### Verify

- Discover and run the repository test execution suite targeting dataclass contracts and field schema transformations.
- Discover and execute the repository static analysis and type checking suite to validate PydanticDataclass protocol conformance.

**Accept when:**

- All automated verification suites validating dataclass transformations, field completion, and schema compilation pass without failure.
- Static type verification confirms that decorated dataclass instances adhere to both StandardDataclass and PydanticDataclass structural protocols.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites verifying dataclass interoperability across supported execution environments.
- Verified by: Static type analysis enforcing protocol conformance for decorated types.
- Verified by: Peer review for modifications affecting metadata extraction or schema compilation routines.
- Violation handling: Changes that mutate foreign dataclass metadata or break standard field reflection contracts are rejected during code review.
- Violation handling: Pull requests lacking test coverage for dataclass protocol compliance cannot be merged.
- Exception process: Exceptions to standard dataclass protocol contracts require architectural review by core framework maintainers with documented justification regarding interoperability impacts.
</enforcement>
