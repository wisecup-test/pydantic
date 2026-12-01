---
version: 2
name: cross-cutting-applications-encapsulate-sensitive-authe-81be
description: "Secret Credential Masking with BaseModel get_secret_value: Applications Encapsulate Sensitive Authentication Tokens Within"
metadata:
  actual:
    adr_id: 81be5660-20d6-40c3-8161-3c2aa16b8690
    status: accepted
    candidate_group_id: e0ef4f44-b9af-4fec-a699-d5e0b640e26b
  scope:
    root: .
    paths:
      - .github/actions/people/**
---

# Secret Credential Masking with BaseModel get_secret_value: Applications Encapsulate Sensitive Authentication Tokens Within

Scope: applies to `.github/actions/people/**`.

These rules are ALWAYS ACTIVE for:
- Configuration models managing authentication credentials for automated script execution
- Network client invocations sending authenticated HTTP requests

### Rules

- **R-81BE5660-001** MUST: Applications MUST encapsulate sensitive authentication tokens within BaseModel configuration settings and retrieve their raw values exclusively via get_secret_value at the network request boundary.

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
