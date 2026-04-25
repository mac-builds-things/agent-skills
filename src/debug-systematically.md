---
name: debug-systematically
description: Use when encountering a bug, unexpected behavior, failing test, or error message. Triggers on stack traces, "why is this failing", "fix this bug", "this isn't working", or any time the root cause isn't obvious.
---

## Overview

Systematic debugging means forming hypotheses and testing them — not applying patches until something stops complaining. The goal is to understand why, fix the root cause, and verify the fix didn't break anything else.

## Steps

1. **Read the error message completely before doing anything else.** Not the first line — the whole thing. Stack traces, context lines, and "caused by" chains all matter. The relevant line is often not the first one.

2. **Identify the failure point precisely:**
   - File and line where execution failed
   - What value was expected vs. what was received
   - Whether this is a runtime error, assertion failure, or wrong output

3. **Form a hypothesis about root cause.** Write it down in one sentence: "I think X is happening because Y." Don't start changing code until you have a hypothesis. Speculative edits without a hypothesis are how debugging sessions turn into multi-hour rabbit holes.

4. **Find the smallest reproducing case.** Can you reproduce the failure with a single function call, a unit test, or a minimal script? Smaller is faster to iterate on and easier to reason about.

5. **Check what changed recently.** Run `git log --oneline -20` and `git diff HEAD~1` — or against the last known-good state. Most bugs are introduced by recent changes. If the failure is new, something new caused it.

6. **Add a failing test that captures the behavior.** Before fixing anything, write a test that fails for the same reason the bug fails. This confirms your hypothesis and prevents regression.

7. **Fix the root cause, not the symptom.** If the symptom is a nil pointer dereference, the root cause is probably unexpected nil input — fix that, don't just add a nil guard. If the symptom is a wrong value, find where the wrong value comes from.

8. **Run the full test suite.** Not just the failing test, and not just the file you edited. `npm test`, `pytest`, `go test ./...` — whatever runs everything.

9. **Confirm the fix holds:**
   - The test you wrote in step 6 now passes
   - No new test failures were introduced
   - The original error no longer appears in any form

## Stop condition

Debugging is complete when: the root cause is identified and fixed, a test covers the fixed behavior, and the full test suite passes. Don't close the loop until all three are true.

## Never

- Don't apply fixes speculatively without a hypothesis.
- Don't stop at "it works now" without understanding why it works now.
- Don't fix only the test output to make it pass — fix the code.
- Don't ignore other failures that appear while running the suite, even if they seem unrelated.
