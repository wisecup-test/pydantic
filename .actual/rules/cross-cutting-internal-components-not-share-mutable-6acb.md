---
version: 2
name: cross-cutting-internal-components-not-share-mutable-6acb
description: "Standard Library copy Module Adoption for Model State Duplication and Metadata Isolation: Internal Components Not Share Mutable Metadata"
metadata:
  actual:
    adr_id: 6acbe9b3-215d-4ba2-930e-e06f45fb413d
    status: accepted
    candidate_group_id: 05f2d0d7-47f9-4c65-8200-1dd14b0e3935
  scope:
    root: .
    paths:
      - pydantic/**
---

# Standard Library copy Module Adoption for Model State Duplication and Metadata Isolation: Internal Components Not Share Mutable Metadata

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Model class definitions, root models, dataclass transformations, and schema generation modules requiring object cloning or mutation isolation.
- Decorator binding proxies and field extraction routines handling reusable metadata annotations.

### Rules

- **R-6ACBE9B3-001** MUST_NOT: Internal components MUST NOT share mutable metadata dictionaries or field constraint registries across disparate class definitions without creating an explicit copy.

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
