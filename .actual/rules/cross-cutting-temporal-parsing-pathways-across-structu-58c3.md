---
version: 2
name: cross-cutting-temporal-parsing-pathways-across-structu-58c3
description: "Adoption of speedate MicrosecondsPrecisionOverflowBehavior for Temporal Input Parsing: Temporal Parsing Pathways Across Structured Textual"
metadata:
  actual:
    adr_id: 58c31bc2-27ac-467a-adf6-776f9d6c4e3c
    status: accepted
    candidate_group_id: 1afdd445-a8c1-48fb-8c6c-4b9644c6c3eb
  scope:
    root: .
    paths:
      - pydantic-core/src/input/**
---

# Adoption of speedate MicrosecondsPrecisionOverflowBehavior for Temporal Input Parsing: Temporal Parsing Pathways Across Structured Textual

Scope: applies to `pydantic-core/src/input/**`.

These rules are ALWAYS ACTIVE for:
- Modules responsible for parsing, validating, or converting temporal representations from input payloads into internal date and time representations.
- Input decoders processing string and structured representations containing timestamp values with sub-second precision.

### Rules

- **R-58C31BC2-001** SHOULD: Temporal parsing pathways across all structured and textual input decoders SHOULD share a consistent configuration of speedate::MicrosecondsPrecisionOverflowBehavior to ensure uniform validation results across payload types.

### Verify

- Discover the workspace build system from repository metadata and run the project's standard static analysis suite.
- Execute the core test suite through the discovered task runner to validate temporal input parsing behavior.

**Accept when:**

- Static analysis checks pass without errors across all input parsing modules.
- All temporal parsing test cases, including microsecond overflow edge cases, pass successfully across all input formats.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline execution on all pull requests.
- Verified by: Architectural and peer code review of input decoding and validation modules.
- Violation handling: Pull requests introducing uncoordinated temporal precision handling or bypassing speedate::MicrosecondsPrecisionOverflowBehavior are blocked until updated to adhere to established parsing contracts.
- Exception process: Submit an architectural exception request detailing the protocol-mandated precision requirement, approved by the engineering architecture team and accompanied by comprehensive regression tests.
</enforcement>
