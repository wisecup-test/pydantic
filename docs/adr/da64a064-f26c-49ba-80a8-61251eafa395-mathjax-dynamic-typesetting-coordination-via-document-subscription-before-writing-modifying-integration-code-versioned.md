---
version: 2
name: da64a064-f26c-49ba-80a8-61251eafa395-mathjax-dynamic-typesetting-coordination-via-document-subscription-before-writing-modifying-integration-code-versioned
description: "MathJax Dynamic Typesetting Coordination via document$ Subscription: Before Writing Modifying Integration Code Versioned"
metadata:
  actual:
    adr_id: da64a064-f26c-49ba-80a8-61251eafa395
    status: accepted
    candidate_group_id: b8733e99-2a2f-44f2-9bfe-edd86add7205
  scope:
    root: .
    paths:
      - docs/extra/**
---

# MathJax Dynamic Typesetting Coordination via document$ Subscription: Before Writing Modifying Integration Code Versioned

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `docs/extra/**`

## Context

- Dynamic document navigation systems update page DOM content asynchronously without full browser reloads.
- Client-side rendering engines such as MathJax require explicit cache clearance, state reset, and typesetting calls when document contents change.
- The document$ observable stream publishes document lifecycle events across view transitions.
- Subscribing to document$ allows coordinated execution of MathJax typesetting lifecycle methods on page transitions.

## Problem Statement

When document content updates dynamically via client-side navigation events, static mathematical notation rendered on initial page load is not automatically reprocessed for newly injected DOM nodes. Without an explicit subscription to document lifecycle events that resets the TeX parser and clears typesetting caches, mathematical formulas fail to render or retain stale state across navigation transitions.

## Decision

- **R-DA64A064-001** MUST: Before writing or modifying integration code using versioned external libraries, the consumer MUST discover the dependency manifest and the repository lock file to resolve and adhere to the exact installed version specifications.

## Policy Block

In scope:

- Client-side document display modules requiring dynamic mathematical formula rendering.
- Lifecycle event handlers responding to dynamic document updates through the document$ observable.

Out of scope:

- Static pages rendered entirely on the server without dynamic client-side DOM replacement.
- Document sections that do not contain mathematical markup or TeX notation.

## Rationale

- Subscribing to the document$ stream guarantees that mathematical notation is evaluated every time new document content enters the DOM.
- Invoking MathJax.startup.output.clearCache, MathJax.typesetClear, and MathJax.texReset ensures that equation numbering and symbol macros do not leak across document transitions.
- Using MathJax.typesetPromise provides asynchronous processing, ensuring DOM updates remain responsive while formulas are compiled.

## Consequences

Positive:

- Mathematical formulas are reliably typeset across dynamic view transitions without full page reloads.
- TeX state and equation numbering reset cleanly on each document emission, preventing cross-document rendering collisions.
- Centralized lifecycle subscription avoids duplicate rendering logic scattered across multiple presentation templates.

Negative:

- Client-side performance may degrade when navigating through documents with extensive mathematical expressions.
- Creates direct coupling to the global MathJax object and its specific startup and output lifecycle methods.

## Alternatives

- Manual invocation of MathJax typesetting within individual template scripts (rejected)
  Rejected because: Scatters rendering lifecycle logic across multiple content templates and leads to inconsistent lifecycle handling.
  When valid: When pages are decoupled and do not share a common document navigation observable.
- Static pre-rendering of mathematical expressions at build time (rejected)
  Rejected because: Increases build artifact size and compilation times while reducing flexibility for dynamic client-side formulas.
  When valid: When all formulas are static and runtime typesetting dependencies must be completely eliminated.

## Risks

- MathJax global object or its methods may be uninitialized when the document$ stream emits.
  Mitigation: Ensure dependency initialization guards verify the presence of the MathJax object before executing lifecycle methods.
  Owner: engineering team
- Concurrent or rapid document transitions could trigger overlapping MathJax.typesetPromise executions.
  Mitigation: Coordinate promise resolution chains or cancel pending rendering tasks before triggering subsequent typesetting cycles.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Verify that the document$ observable is defined and ready to receive subscriptions prior to attaching the callback.
- Ensure that cache clearance and TeX reset operations execute before initiating the asynchronous typesetting promise to guarantee clean state.

## Continuation Context

Verify commands:

- Discover the repository test runner script from the manifest and execute unit tests covering client lifecycle integration.
- Discover the repository static analysis and linting scripts to verify adherence to observable subscription conventions.

Accept when:

- All tests verifying document$ subscription callbacks and MathJax lifecycle invocations pass without error.
- Static analysis validates that MathJax typesetting calls are contained within authorized lifecycle handlers.

## Enforcement

- Verified by: Automated test suites executed in continuous integration verifying lifecycle subscription behavior.
- Verified by: Peer code review checking that typesetting methods are invoked exclusively through the designated observable subscription.
- Violation handling: Pull requests containing uncoordinated or direct typesetting calls outside the lifecycle subscriber are blocked.
- Violation handling: Code review comments require refactoring ad-hoc rendering calls into the central subscription pattern.
- Exception process: Exceptions require documented justification submitted to the architecture team detailing why dynamic subscription cannot meet rendering needs.
