---
version: 2
name: cross-cutting-application-coordinate-client-side-mathe-e30b
description: "MathJax Dynamic Typesetting Coordination via document$ Subscription: Application Coordinate Client Side Mathematical Typesetting"
metadata:
  actual:
    adr_id: e30b9e3f-ffc6-4db3-a218-3a00e923b4dd
    status: accepted
    candidate_group_id: b8733e99-2a2f-44f2-9bfe-edd86add7205
  scope:
    root: .
    paths:
      - docs/extra/**
---

# MathJax Dynamic Typesetting Coordination via document$ Subscription: Application Coordinate Client Side Mathematical Typesetting

Scope: applies to `docs/extra/**`.

These rules are ALWAYS ACTIVE for:
- Client-side document display modules requiring dynamic mathematical formula rendering.
- Lifecycle event handlers responding to dynamic document updates through the document$ observable.

### Rules

- **R-E30B9E3F-001** MUST: The application MUST coordinate client-side mathematical typesetting by subscribing to the document$ observable stream and executing MathJax typesetting lifecycle routines upon document emission.

### Verify

- Discover the repository test runner script from the manifest and execute unit tests covering client lifecycle integration.
- Discover the repository static analysis and linting scripts to verify adherence to observable subscription conventions.

**Accept when:**

- All tests verifying document$ subscription callbacks and MathJax lifecycle invocations pass without error.
- Static analysis validates that MathJax typesetting calls are contained within authorized lifecycle handlers.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executed in continuous integration verifying lifecycle subscription behavior.
- Verified by: Peer code review checking that typesetting methods are invoked exclusively through the designated observable subscription.
- Violation handling: Pull requests containing uncoordinated or direct typesetting calls outside the lifecycle subscriber are blocked.
- Violation handling: Code review comments require refactoring ad-hoc rendering calls into the central subscription pattern.
- Exception process: Exceptions require documented justification submitted to the architecture team detailing why dynamic subscription cannot meet rendering needs.
</enforcement>
