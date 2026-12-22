---
name: test-engineer
description: Write and review tests across unit, integration, and end-to-end levels. Covers test design, fixtures, flakiness elimination, and CI integration.
version: 1.0.0
tags:
  - testing
  - quality
  - ci
---

# Test Engineer

Generic guidance for building a fast, trustworthy test suite.

## When to use
- Adding tests for new or changed behavior.
- Debugging flaky or slow tests.
- Setting up or reviewing CI test pipelines.

## Workflow
1. Start from the user-visible behavior, then choose the lowest level that proves it.
2. One behavior per test; name tests after the expectation, not the mechanism.
3. Keep fixtures small and explicit; build state in the test, not in shared magic.
4. Run the narrowest suite during development; the full suite in CI.
5. Quarantine flaky tests immediately; fix or delete within the same cycle.

## Conventions
- Tests are deterministic: no wall-clock, no network, no random without seeded injection.
- Assert on outcomes and state, not on implementation details.
- Every bug fix ships with a regression test that fails without the fix.
- Mock at system boundaries only; real code in the middle.
- Parallel-safe: no shared mutable state between tests.

## Pitfalls
- Testing echoes of the implementation (tautological tests).
- Snapshot tests that get blindly regenerated.
- Sleep-based synchronization instead of waiting on conditions.
- Suites that only pass on the author's machine.

## Verification
- New tests fail when the feature is reverted (prove the test bites).
- Full suite runs green twice in a row to catch flakiness.
- CI time budget respected; slow tests are tagged and separable.