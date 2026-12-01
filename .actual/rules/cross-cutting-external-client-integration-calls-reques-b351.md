---
version: 2
name: cross-cutting-external-client-integration-calls-reques-b351
description: "Secret Credential Masking with BaseModel get_secret_value: External Client Integration Calls Requests Pass"
metadata:
  actual:
    adr_id: b35173db-bf0f-459f-a81f-435b50d41d5c
    status: accepted
    candidate_group_id: e0ef4f44-b9af-4fec-a699-d5e0b640e26b
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Secret Credential Masking with BaseModel get_secret_value: External Client Integration Calls Requests Pass

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Configuration models managing authentication credentials for automated script execution
- Network client invocations sending authenticated HTTP requests

### Rules

- **R-B35173DB-001** MUST: External client integration calls using requests MUST pass unmasked secrets directly into request headers via get_secret_value without storing the unmasked token in intermediate persistent variables.

### Verify

- grep -rn 'get_secret_value' .
- grep -rn 'model_dump_json' .

**Accept when:**

- Secret configuration values are extracted exclusively using get_secret_value within HTTP client request construction.
- Configuration serialization via model_dump_json does not expose raw credential strings in logged output.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated code review and static analysis scans verifying secret access patterns
- Verified by: Continuous integration test suites checking for credential leakage in test log output
- Violation handling: Pull requests exposing unmasked tokens or bypassing get_secret_value are blocked from merging.
- Violation handling: Detected credential leaks in test output trigger immediate remediation and credential rotation.
- Exception process: Exceptions require documented justification submitted to the security lead.
- Exception process: Temporary waivers must specify a remediation deadline and compensating controls.
</enforcement>
