---
version: 2
name: cross-cutting-configuration-models-inheriting-basemode-5812
description: "Secret Credential Masking with BaseModel get_secret_value: Configuration Models Inheriting Basemodel Restrict Token"
metadata:
  actual:
    adr_id: 58121d8a-b6a0-4dbe-a453-e8ceff607cce
    status: accepted
    candidate_group_id: e0ef4f44-b9af-4fec-a699-d5e0b640e26b
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Secret Credential Masking with BaseModel get_secret_value: Configuration Models Inheriting Basemodel Restrict Token

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Configuration models managing authentication credentials for automated script execution
- Network client invocations sending authenticated HTTP requests

### Rules

- **R-58121D8A-001** SHOULD: Configuration models inheriting from BaseModel SHOULD restrict token unmasking to the immediate scope of external API execution.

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
