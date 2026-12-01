---
version: 2
name: cross-cutting-before-implementing-modifying-dependenci-f5fb
description: "BaseModel Schema Validation for External Service Contracts: Before Implementing Modifying Dependencies Supporting Schema"
metadata:
  actual:
    adr_id: f5fb160a-2527-4fe4-a5a7-3a6db7df728d
    status: accepted
    candidate_group_id: 8c57c724-30bf-4c31-9012-c81252b00b77
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# BaseModel Schema Validation for External Service Contracts: Before Implementing Modifying Dependencies Supporting Schema

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Boundary integration components that consume external HTTP or GraphQL endpoints.
- Data deserialization routines processing incoming external structured payloads.
- Configuration management components handling sensitive access tokens.

### Rules

- **R-F5FB160A-001** MUST: Before implementing or modifying dependencies supporting schema validation, the engineering team MUST locate the repository dependency manifest and lock artifact to inspect and bind to the exact resolved library version.

### Verify

- Discover and execute the repository unit test suite covering boundary schema validation and error deserialization routines.
- Discover and execute the repository type checker and static analysis harness to verify model type annotations and secret handling conformance.

**Accept when:**

- All boundary response parsing test cases pass without runtime type errors or uncaught validation exceptions.
- Static type analysis passes with zero type mismatch errors on all BaseModel definitions and field access sites.
- Automated test suites confirm secret token values are never printed in plain text during configuration serialization or error reporting.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines validating unit tests and static type checking across pull requests.
- Verified by: Mandatory architectural peer review of newly introduced external service contract models.
- Violation handling: Pull requests failing schema validation tests or containing unvalidated dictionary access will be blocked from merging.
- Violation handling: Code reviews will reject pull requests that expose raw secret fields or bypass structured model parsing at integration boundaries.
- Exception process: Submit an exception request detailing the performance or compatibility constraint to the lead architect for formal review and signed approval.
</enforcement>
