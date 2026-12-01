---
version: 2
name: deb0a8c5-2c55-4c42-817c-d81cfdc1bbc0-adoption-of-the-standard-warnings-library-for-model-construction-diagnostics-and-api-deprecations-diagnostic-deprecation-warning-275c130f832848c5
description: "Adoption of the Standard Warnings Library for Model Construction Diagnostics and API Deprecations: Diagnostic Deprecation Warning Emissions Within Metaclasses"
metadata:
  actual:
    adr_id: deb0a8c5-2c55-4c42-817c-d81cfdc1bbc0
    status: accepted
    candidate_group_id: 06e4d66d-f027-4efc-9822-36804208de91
  scope:
    root: .
    paths:
      - pydantic/**
---

# Adoption of the Standard Warnings Library for Model Construction Diagnostics and API Deprecations: Diagnostic Deprecation Warning Emissions Within Metaclasses

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `pydantic/**`

## Context

- Framework metaclasses and internal construction utilities must communicate contract violations, deprecated attribute accesses, and decorator collisions during class definition.
- Raising hard exceptions during class construction or attribute lookup breaks backward compatibility and prevents user migration across framework updates.
- Standard logging subsystems require runtime logger configuration and handlers that may not be initialized when classes are imported or defined at module scope.
- The standard warnings library provides an established mechanism for non-fatal diagnostic messaging that can be selectively filtered, tested, or escalated by consuming codebases.

## Problem Statement

Framework class construction and introspection routines require a structured, non-fatal mechanism to alert developers to decorator conflicts, suboptimal class inheritance hierarchies, unsupported virtual subclass registrations, and deprecated attributes during class definition without halting execution or requiring complex logging infrastructure.

## Decision

- **R-DEB0A8C5-001** MUST: Diagnostic and deprecation warning emissions within metaclasses and namespace dictionaries MUST supply a caller-relative stack level parameter to ensure emitted warnings attribute the diagnostic location to user-defined class definitions rather than internal framework methods.

## Policy Block

In scope:

- Model class construction routines and metaclass lifecycle methods.
- Namespace dictionary implementations that intercept class attribute assignment.
- Public interfaces, class properties, and attributes undergoing phased deprecation.
- Subclass registration and inheritance validation procedures.

Out of scope:

- Critical syntax errors, invalid type structures, or unrecoverable schema compilation failures that halt model construction.
- Runtime data validation failures occurring during model instantiation or parsing.
- Internal logging and telemetry intended strictly for service operations.

Exceptions:

- **EXC-20-001** A class definition error renders the model fundamentally unconstructable or introduces irreversible schema corruption.
  Approval: Architecture review lead
  Documentation: Document the fatal exception rationale and error type in the model construction specification.

## Rationale

- Standard warnings provide an established non-disruptive feedback loop that alerts developers to deprecated patterns and configuration flaws while maintaining backward compatibility.
- Configuring caller-relative stack levels ensures that the emitted warning pinpoints the exact line in user application code where the problematic class or attribute is declared rather than pointing to internal framework plumbing.
- Custom warning categories empower downstream consumers and automated test suites to selectively capture, silence, or convert specific framework warnings into hard errors during migration cycles.

## Consequences

Positive:

- Enables gradual migration paths for consumers by signaling deprecations without breaking runtime execution.
- Improves developer experience by directing warning diagnostics directly to user class declarations via caller-adjusted stack levels.
- Allows precise filtering and assertion in downstream test suites through categorized warning classes.

Negative:

- Excessive or unmanaged warning emissions can introduce noise into application execution output if unaddressed by consumer filtering.
- Stack level adjustments require maintenance when refactoring internal call hierarchies to prevent misattributing warning source locations.

## Alternatives

- Raising immediate runtime exceptions for deprecated attributes and decorator collisions (rejected)
  Rejected because: Fatal exceptions cause breaking changes across minor releases and prevent incremental adoption and migration of updated APIs.
  When valid: When a configuration error prevents safe execution or introduces irreversible schema corruption.
- Using standard application logging frameworks for deprecation and diagnostic messaging (rejected)
  Rejected because: Application logging requires active logger configuration that may not be initialized during module-level class definition and is easily missed by testing assertions.
  When valid: When emitting runtime operational events during server or background process execution.

## Risks

- Incorrect stack level offsets resulting from internal refactoring may attribute warnings to internal framework helpers instead of user definitions.
  Mitigation: Implement automated regression tests that capture emitted warnings and assert source frame locations against caller code.
  Owner: framework architecture team
- Developers may ignore non-fatal warnings indefinitely, accumulating deprecated calls.
  Mitigation: Provide documentation on escalating warning categories to exceptions in continuous integration environments.
  Owner: framework architecture team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Verify that all warning call sites adjust the stack level parameter to account for intermediate metaclass wrapper frames so diagnostics highlight user call sites.
- Define dedicated warning categories subclassing standard warning types to enable fine-grained consumer filtering and escalation.

## Continuation Context

Verify commands:

- Discover the project test execution runner from repository metadata and execute test suites validating warning emission and stack level attribution.
- Discover and run the repository static analysis suite to verify warning category classifications and parameter compliance.
- Discover the warning filtering configuration in the testing framework to ensure expected warnings are captured during automated test execution.

Accept when:

- All class construction deprecations and decorator collisions emit categorized warnings without raising unhandled runtime exceptions.
- Emitted warnings correctly identify the user model definition frame rather than internal framework call sites.
- Automated test suites capture and assert warning types and message contents across deprecated code paths.

## Enforcement

- Verified by: Automated unit and integration test suites asserting warning emission, category types, and message strings.
- Verified by: Continuous integration test runs verifying zero unhandled deprecation warnings under strict warning modes.
- Verified by: Architecture and code review procedures for all modifications to metaclass and namespace handling code.
- Violation handling: Pull requests emitting unclassified warnings or failing to provide caller-relative stack levels will be rejected during review.
- Violation handling: Test failures resulting from unexpected warning emissions or misattributed source frames will block integration.
- Exception process: Submit an architectural review request detailing the necessity of suppressing or substituting a warning mechanism, with approval from the framework architecture lead.
