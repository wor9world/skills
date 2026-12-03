---
name: test-driven-development
description: Implement or change software behavior using a failing test, the smallest passing implementation, and a verified refactor; use when adding features, fixing regressions, or changing contracts in a testable codebase.
---

# Test-Driven Development

## Purpose
Make behavior changes observable and reduce regressions by using tests as executable specifications.

## When not to use
Do not force unit tests for exploratory prototypes, purely visual review, or work where no meaningful automated test seam exists. In those cases define an alternative observable verification method.

## Inputs
- Expected behavior and constraints.
- Relevant code and existing test conventions.
- Available test commands and environment requirements.

## Procedure
1. Inspect existing behavior, architecture, and test conventions before editing.
2. Identify the smallest externally observable behavior to change.
3. Write a focused test that expresses the expected behavior.
4. Run that test and confirm it fails for the intended reason. If it fails for setup or unrelated reasons, fix the test setup first.
5. Implement the smallest change that makes the test pass.
6. Run the focused test, then relevant regression tests.
7. Refactor only while tests remain green; avoid unrelated cleanup.
8. Review edge cases, error paths, and compatibility where relevant.

## Output
- Behavior changed and test added/updated.
- Exact test commands and observed results.
- Any tests not run and why.

## Safety and boundaries
- Never weaken or delete a test merely to obtain a passing result without demonstrating that the test is invalid.
- Do not replace meaningful assertions with snapshots or broad mocks that cannot detect the target regression.
- Do not claim full-suite validation after running only a focused test.

## Failure handling
If tests cannot run, report the blocker and use the strongest available static or manual verification. Mark the result as unverified rather than implying success.
