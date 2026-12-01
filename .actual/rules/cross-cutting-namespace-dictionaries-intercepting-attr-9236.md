---
version: 2
name: cross-cutting-namespace-dictionaries-intercepting-attr-9236
description: "Adoption of the Standard Warnings Library for Model Construction Diagnostics and API Deprecations: Namespace Dictionaries Intercepting Attribute Definitions Check"
metadata:
  actual:
    adr_id: 923604af-7fc9-4c86-bcd1-8ad72c11e8f4
    status: accepted
    candidate_group_id: 06e4d66d-f027-4efc-9822-36804208de91
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of the Standard Warnings Library for Model Construction Diagnostics and API Deprecations: Namespace Dictionaries Intercepting Attribute Definitions Check

Scope: applies to `pydantic/**`.

These rules are ALWAYS ACTIVE for:
- Model class construction routines and metaclass lifecycle methods.
- Namespace dictionary implementations that intercept class attribute assignment.
- Public interfaces, class properties, and attributes undergoing phased deprecation.
- Subclass registration and inheritance validation procedures.

### Rules

- **R-923604AF-001** SHOULD: Namespace dictionaries intercepting attribute definitions SHOULD check for existing descriptor proxies and emit collision warnings prior to replacing the attribute binding.

### Verify

- Discover the project test execution runner from repository metadata and execute test suites validating warning emission and stack level attribution.
- Discover and run the repository static analysis suite to verify warning category classifications and parameter compliance.
- Discover the warning filtering configuration in the testing framework to ensure expected warnings are captured during automated test execution.

**Accept when:**

- All class construction deprecations and decorator collisions emit categorized warnings without raising unhandled runtime exceptions.
- Emitted warnings correctly identify the user model definition frame rather than internal framework call sites.
- Automated test suites capture and assert warning types and message contents across deprecated code paths.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated unit and integration test suites asserting warning emission, category types, and message strings.
- Verified by: Continuous integration test runs verifying zero unhandled deprecation warnings under strict warning modes.
- Verified by: Architecture and code review procedures for all modifications to metaclass and namespace handling code.
- Violation handling: Pull requests emitting unclassified warnings or failing to provide caller-relative stack levels will be rejected during review.
- Violation handling: Test failures resulting from unexpected warning emissions or misattributed source frames will block integration.
- Exception process: Submit an architectural review request detailing the necessity of suppressing or substituting a warning mechanism, with approval from the framework architecture lead.
</enforcement>
