---
version: 2
name: cross-cutting-hashtable-low-level-table-management-a577
description: "Adoption of hashbrown::HashTable for Low-Level Table Management: Implementations Integrating Table Structures Cyclic Reference"
metadata:
  actual:
    adr_id: a577bb2a-1f46-4373-b065-55ccb9d7eefc
    status: accepted
    candidate_group_id: 529ea82f-e9d6-43aa-a872-0f08935f4014
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of hashbrown::HashTable for Low-Level Table Management: Implementations Integrating Table Structures Cyclic Reference

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal modules managing low-level table structures, cyclic reference tracking, and garbage collection traversal contracts.

### Rules

- **R-A577BB2A-001** MUST: Implementations integrating table structures with cyclic reference tracking MUST propagate PyVisit visitor callbacks and handle PyTraverseError outcomes cleanly across table entries.

### Verify

- Discover the workspace build and test execution configuration from the project repository and execute test passes for core collection modules.
- Discover the static verification commands from the project manifest and execute type checking and linting across native modules.

**Accept when:**

- Automated test execution suites run and pass without memory corruption or segmentation faults during table lookup and garbage collection traversal.
- Static verification workflows pass with zero unresolved symbols or unhandled table traversal errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis passes and compilation verification workflows.
- Verified by: Automated test suites exercising table lookups and garbage collection traversal paths.
- Verified by: Peer code review verifying adherence to raw table constraints and safety invariants.
- Violation handling: Automated pull request checks fail if prohibited high-level collections replace raw table invariants in designated core modules.
- Violation handling: Code review blocks merges containing unreviewed data structure substitutions in garbage collection routines.
- Exception process: Submit an architectural change request detailing memory profiles and structural justification when alternative data structures are required.
- Exception process: Obtain approval from module maintainers before introducing alternative hashing collections in core paths.
</enforcement>
