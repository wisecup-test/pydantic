---
version: 2
name: cross-cutting-domain-access-layers-not-unvalidated-872a
description: "BaseModel Schema Validation for External Service Contracts: Domain Access Layers Not Unvalidated Remote"
metadata:
  actual:
    adr_id: 872aa4df-7d6b-4fe7-bd68-66142ea86f59
    status: accepted
    candidate_group_id: 8c57c724-30bf-4c31-9012-c81252b00b77
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# BaseModel Schema Validation for External Service Contracts: Domain Access Layers Not Unvalidated Remote

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Boundary integration components that consume external HTTP or GraphQL endpoints.
- Data deserialization routines processing incoming external structured payloads.
- Configuration management components handling sensitive access tokens.

### Rules

- **R-872AA4DF-001** MUST_NOT: Domain access layers MUST NOT access unvalidated remote response dictionaries directly across integration boundaries.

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
