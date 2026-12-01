---
version: 2
name: 81be5660-20d6-40c3-8161-3c2aa16b8690-secret-credential-masking-with-basemodel-get-secret-value-applications-encapsulate-sensitive-authentication-tokens-within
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `.github/actions/people/**`

## Context

- Configuration objects load sensitive access tokens alongside non-sensitive execution parameters for automated tasks.
- System execution involves diagnostic logging where entire configuration objects are serialized using model_dump_json.
- Unmasked string representations of tokens risk accidental exposure in log collectors and diagnostic traces.
- External HTTP operations require plain-text credential headers to authenticate against upstream API services.

## Problem Statement

Automated workflow scripts require authentication tokens to communicate with external APIs, while concurrently emitting serialized configuration telemetry for debugging. Storing tokens as standard unmasked strings exposes credentials to log leakage during configuration dumps, requiring an encapsulation boundary that masks tokens during serialization while allowing explicit unmasking at network call sites.

## Decision

- **R-81BE5660-001** MUST: Applications MUST encapsulate sensitive authentication tokens within BaseModel configuration settings and retrieve their raw values exclusively via get_secret_value at the network request boundary.

## Policy Block

In scope:

- Configuration models managing authentication credentials for automated script execution
- Network client invocations sending authenticated HTTP requests

Out of scope:

- Non-sensitive configuration parameters and public API metadata
- Internal data transfer models that do not ingest or transmit authentication secrets

## Rationale

- Direct use of get_secret_value ensures that secrets are exposed only at the exact point of consumption in HTTP request headers.
- Masking token fields within BaseModel structures prevents accidental credential disclosure when invoking serialization methods like model_dump_json.
- Explicit method invocation establishes an auditable call pattern across the codebase for secret access.

## Consequences

Positive:

- Prevents credential leakage in log streams and telemetry payloads produced by model serialization.
- Enforces explicit developer intent whenever a raw secret value is extracted for network transmission.
- Maintains clear architectural separation between structured configuration definitions and raw authentication tokens.

Negative:

- Requires developers to invoke get_secret_value explicitly rather than accessing credentials as direct string attributes.
- Increases dependency on model encapsulation schemas for simple automation scripts.

## Alternatives

- Store credentials as plain string attributes on configuration objects (rejected)
  Rejected because: Plain string values are automatically serialized by model_dump_json and logged directly, leaking credentials into diagnostic output.
  When valid: Only valid when configuration models contain exclusively public parameters that carry no confidentiality requirements.
- Access raw environment variables directly within request call sites without model encapsulation (rejected)
  Rejected because: Direct environment reads bypass schema validation and decouple configuration validation from application initialization.
  When valid: Only valid in minimal one-line throwaway scripts where configuration schemas are not adopted.

## Risks

- Developers may inadvertently assign the output of get_secret_value to an intermediate logged variable.
  Mitigation: Inline secret retrieval directly into client header construction to prevent intermediate variable persistence.
  Owner: Engineering Team
- A missing secret input could cause runtime failures if not validated at model instantiation.
  Mitigation: Ensure configuration schemas validate required secret fields during initialization before executing workflow operations.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Define secret attributes within BaseModel configuration classes such that string representations and JSON serializations redact the sensitive value.
- Pass get_secret_value invocations directly into the authorization header map of HTTP client requests.

## Continuation Context

Verify commands:

- grep -rn 'get_secret_value' .
- grep -rn 'model_dump_json' .

Accept when:

- Secret configuration values are extracted exclusively using get_secret_value within HTTP client request construction.
- Configuration serialization via model_dump_json does not expose raw credential strings in logged output.

## Enforcement

- Verified by: Automated code review and static analysis scans verifying secret access patterns
- Verified by: Continuous integration test suites checking for credential leakage in test log output
- Violation handling: Pull requests exposing unmasked tokens or bypassing get_secret_value are blocked from merging.
- Violation handling: Detected credential leaks in test output trigger immediate remediation and credential rotation.
- Exception process: Exceptions require documented justification submitted to the security lead.
- Exception process: Temporary waivers must specify a remediation deadline and compensating controls.
