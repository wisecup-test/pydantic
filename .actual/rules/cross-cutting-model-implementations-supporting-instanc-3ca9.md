---
version: 2
name: cross-cutting-model-implementations-supporting-instanc-3ca9
description: "Standard Library copy Module Adoption for Model State Duplication and Metadata Isolation: Model Implementations Supporting Instance Duplication Implement"
metadata:
  actual:
    adr_id: 3ca9f87b-8f88-4de8-93e6-559019670e89
    status: accepted
    candidate_group_id: 05f2d0d7-47f9-4c65-8200-1dd14b0e3935
  scope:
    root: .
    paths:
      - pydantic/**
---

# Standard Library copy Module Adoption for Model State Duplication and Metadata Isolation: Model Implementations Supporting Instance Duplication Implement

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Model class definitions, root models, dataclass transformations, and schema generation modules requiring object cloning or mutation isolation.
- Decorator binding proxies and field extraction routines handling reusable metadata annotations.

### Rules

- **R-3CA9F87B-001** MUST: Model implementations supporting instance duplication MUST implement __copy__ and __deepcopy__ protocols to explicitly manage state reproduction through shallow and deep copies of internal state dictionaries and field tracking sets.

### Verify

- Find and execute the repository test runner targeting model copy and deepcopy unit suites to verify state isolation.
- Locate and run static analysis linters across the codebase to ensure no direct mutation of shared metadata dictionaries occurs without prior copy invocations.

**Accept when:**

- All unit tests verifying model instance duplication, shallow copy, and deepcopy protocols pass without errors.
- Field configuration isolation tests confirm that mutating derived field metadata does not alter source type annotations.
- Decorator binding tests verify that decorator metadata instances are cloned per class attachment.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing model duplication and metadata cloning validation suites.
- Verified by: Peer code review verification ensuring all new metadata transformations and model copy methods use copy or deepcopy.
- Violation handling: Pull requests mutating shared metadata without explicit copy invocation will be rejected during automated testing or code review.
- Violation handling: Detected state leakage defects will be flagged as blocking issues requiring remediation before merging.
- Exception process: Submit an architecture review request detailing the performance rationale and proving immutability guarantees for the uncopied data structure.
</enforcement>
