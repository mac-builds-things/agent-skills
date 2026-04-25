---
name: smoke-test
description: Use after making code changes to verify nothing is broken before committing. Triggers on "run smoke tests", "verify the app still works", "check nothing broke", or automatically after significant code changes.
---

## Overview

A smoke test is the minimum check that the app still starts, routes respond, and critical paths aren't broken. It's not exhaustive — it's a fast signal that you haven't shipped a crash.

## Steps

1. **Make sure the app is running.** Check if the dev server is up. If not, start it (`npm run dev`, `rails s`, `python manage.py runserver`, etc.) and wait for it to be ready before proceeding.

2. **Run the smoke test command.** Look for a dedicated smoke test target:
   ```bash
   npm run smoke
   # or
   make smoke
   # or
   pytest tests/smoke/
   ```
   If there's no smoke target, run the fastest subset of the test suite: `npm test -- --testPathPattern=smoke` or equivalent.

3. **Read the output — don't just check the exit code.** Look for a `"passed": true/false` field, a summary line, or failure details. Exit code 0 with hidden failures is possible in some harnesses.

4. **If all checks passed:** Report the summary — number of checks, duration, which routes or paths were verified. "Smoke passed (12 checks, 4.2s)" is sufficient.

5. **If any check failed:**
   - Read the `failures` array or failure output in full
   - Identify: which specific check failed, which route or component, what the error was
   - Capture the error message and any screenshot path if available
   - Determine: is this a pre-existing failure or something you introduced?

6. **For failures you introduced:** Fix the failure before moving on. Re-run smoke after fixing to confirm it's resolved — a single fix can mask a second failure.

7. **For pre-existing failures:** Document them. Don't fix things outside your scope without flagging it. Don't let pre-existing failures silently cover up new ones.

## Stop condition

Smoke test is complete when all checks pass and you've reported the summary, or you've identified and documented all failures. Never commit over a failing smoke test without a conscious, documented decision to do so.

## Never

- Don't skip the smoke test because you're confident the change was small.
- Don't read only the exit code — read the actual output.
- Don't commit with a failing smoke and leave a comment "smoke is flaky" without verifying that it was actually flaky before your change.
