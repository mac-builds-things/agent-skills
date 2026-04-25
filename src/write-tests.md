---
name: write-tests
description: Use when asked to add tests, improve coverage, or test a new feature. Triggers on "write tests for this", "add tests", "improve coverage", "this needs tests".
---

## Overview

Tests are executable documentation that tell future readers what the code is supposed to do. Write tests that fail for the right reason when the code is wrong, and pass for the right reason when it's correct.

## Steps

1. **Read the code under test first.** Understand its inputs, outputs, side effects, and failure modes before writing a single test. If you don't understand what the code is supposed to do, you can't write a meaningful test for it.

2. **Identify the test cases you need:**
   - Happy path: typical input, expected output
   - Edge cases: empty input, single element, maximum value, zero, nil/null
   - Error cases: invalid input, missing required data, upstream failure
   - Boundary conditions: off-by-one, type boundaries, length limits

3. **Write the simplest test that captures each case.** One assertion per test where possible. A test that checks ten things at once is ten tests that can't be diagnosed independently when they fail.

4. **Test behavior, not implementation.** Test what the function does (given X, returns Y), not how it does it (calls internal method Z). Tests coupled to implementation details break every time you refactor, even when behavior is unchanged.

5. **Use descriptive test names.** The test name should read like a sentence describing the expected behavior:
   - `test_returns_empty_list_when_no_matching_records` — good
   - `test_1` — useless
   - `test_filter` — too vague
   
   When the test fails in CI, the name is the first thing a human reads.

6. **Don't mock what you can test directly.** Mocks are useful for external services, slow I/O, and truly non-deterministic behavior. Don't mock your own models, utility functions, or logic just to isolate a unit. Over-mocking makes tests pass while the real integration is broken.

7. **Run the tests.** All of them — not just the ones you wrote. A new test that passes in isolation but breaks an existing test is still a problem.

8. **Check coverage if tooling supports it.** Look for coverage on the paths that matter: the happy path, the error branches, the edge cases you identified in step 2. Don't chase 100% — coverage of unreachable code is noise. Coverage of critical error handling is essential.

## Stop condition

Done when: all new tests pass, no existing tests were broken, and the tests cover the meaningful behaviors of the code (not just the obvious happy path). Report what you tested and why those cases were chosen.

## Never

- Don't write tests that only verify the code runs without throwing an error — test the actual output.
- Don't write a test, see it pass, and move on without asking why it passes (especially if it's a new test for existing code — it might be testing the wrong thing).
- Don't add tests for private/internal functions just to hit a coverage number.
- Don't remove or disable existing tests to make your new tests pass.
