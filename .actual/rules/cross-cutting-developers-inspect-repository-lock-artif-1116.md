---
version: 2
name: cross-cutting-developers-inspect-repository-lock-artif-1116
description: "Adoption of jiter for Structured JSON Value Parsing and Error Representation: Developers Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: 11167754-8466-4093-923e-bfb7d112c528
    status: accepted
    candidate_group_id: 56e0a179-8a15-4314-b841-5f1748c523ef
  scope:
    root: .
    paths:
      - pydantic-core/src/**
---

# Adoption of jiter for Structured JSON Value Parsing and Error Representation: Developers Inspect Repository Lock Artifact Determine

Scope: applies to `pydantic-core/src/**`.

These rules are ALWAYS ACTIVE for:
- Input abstraction contracts and validation traits processing structured JSON data
- Validation line error construction routines capturing input values and location metadata

### Rules

- **R-11167754-001** MUST: Developers MUST inspect the repository lock artifact to determine the exact resolved version of the jiter dependency and verify that all referenced APIs exist in the documentation for that resolved version before implementation.

### Verify

- Discover the workspace build and test execution configuration from the project repository and run the test suite covering input parsing and error abstractions.
- Execute the repository static analysis and contract verification checks to confirm conformance of input abstraction traits and line error constructors.

**Accept when:**

- The project test suite passes with all input validation contracts and line error constructors correctly handling jiter::JsonValue inputs.
- Static verification confirms that all public contracts for input abstractions and line errors satisfy required trait bounds without compilation errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing compiler validation and unit test suites across all input and error modules
- Verified by: Peer code reviews auditing input trait implementations and error constructors for direct jiter::JsonValue usage
- Violation handling: Pull requests introducing intermediate host runtime conversions for JSON payloads or bypassing jiter::JsonValue in line errors will be blocked until remediated.
- Exception process: Architectural exceptions require written justification documented in an issue and approval from project maintainers.
</enforcement>
