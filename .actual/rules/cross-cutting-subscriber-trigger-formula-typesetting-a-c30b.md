---
version: 2
name: cross-cutting-subscriber-trigger-formula-typesetting-a-c30b
description: "MathJax Dynamic Typesetting Coordination via document$ Subscription: Subscriber Trigger Formula Typesetting Asynchronous Mathjax"
metadata:
  actual:
    adr_id: c30b1686-c90a-465c-b49d-418c4945f9dc
    status: accepted
    candidate_group_id: b8733e99-2a2f-44f2-9bfe-edd86add7205
  scope:
    root: .
    paths:
      - docs/extra/**
---

# MathJax Dynamic Typesetting Coordination via document$ Subscription: Subscriber Trigger Formula Typesetting Asynchronous Mathjax

Scope: applies to `docs/extra/**`.

These rules are ALWAYS ACTIVE for:
- Client-side document display modules requiring dynamic mathematical formula rendering.
- Lifecycle event handlers responding to dynamic document updates through the document$ observable.

### Rules

- **R-C30B1686-001** MUST: The subscriber MUST trigger formula typesetting using the asynchronous MathJax.typesetPromise API to avoid blocking the main rendering thread.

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
