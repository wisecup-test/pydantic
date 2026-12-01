---
version: 2
name: cross-cutting-classes-conforming-pydanticdataclass-con-23b2
description: "dataclasses Module Adoption and Protocol Integration via PydanticDataclass: Classes Conforming Pydanticdataclass Contract Expose Core"
metadata:
  actual:
    adr_id: 23b292e9-de1d-4f9f-8b9b-2305c84cfdcb
    status: accepted
    candidate_group_id: bfff1242-4ce9-4af7-b0d1-09c0efa73141
  scope:
    root: .
---

# dataclasses Module Adoption and Protocol Integration via PydanticDataclass: Classes Conforming Pydanticdataclass Contract Expose Core

Scope: applies to `**/*`.

These rules are ALWAYS ACTIVE for:
- Components defining, decorating, or introspecting structured data representations conforming to dataclass conventions.
- Internal utilities that compile validation schemas, serialization protocols, or dynamic function signatures for structured types.

### Rules

- **R-23B292E9-001** MUST: Classes conforming to the PydanticDataclass contract MUST expose core runtime descriptors including __pydantic_core_schema__, __pydantic_validator__, and __pydantic_serializer__.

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
