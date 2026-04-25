---
name: pr-review
description: Use when asked to review a pull request, review a diff, or give feedback on code changes. Triggers on "review this PR", "review this diff", "what do you think of these changes", or when given a diff to analyze.
---

## Overview

A PR review is a quality gate, not a formality. The goal is to find real problems — logic errors, missing tests, broken assumptions — before they ship. Say what's good, say what's broken, be specific.

## Steps

1. **Read the PR title and description first.** Understand the stated intent before looking at code. If there's no description, that's worth noting. The intent is your frame — you're checking whether the code does what it claims.

2. **Walk the diff with intent in mind.** For each changed file, ask: does this change serve the stated goal? Is there divergence between what the description says and what the code actually does?

3. **Check test coverage.** For every modified source file, look for a corresponding test file change. If source changed but tests didn't, ask why. Missing test coverage on changed behavior is one of the most common review failures.

4. **Look actively for:**
   - Logic errors: off-by-one, wrong comparison operator, inverted boolean
   - Edge cases not handled: empty input, null/nil, zero, maximum value, concurrent access
   - Broken invariants: does this change violate an assumption the rest of the codebase relies on?
   - Security-adjacent patterns: unsanitized input, hardcoded credentials, exposed internals, overly permissive auth
   - Performance regressions: N+1 queries, unnecessary re-renders, blocking calls in hot paths

5. **Grade each finding:**
   - **Critical** — must fix before merging; correctness or security issue
   - **Warning** — should address; likely to cause problems in production or over time
   - **Suggestion** — worth making; cleaner, clearer, or safer, but not blocking
   - **Nitpick** — take or leave; minor style or naming preference

6. **For each finding, state:**
   - File and line number (or range)
   - What the issue is, concretely
   - Why it matters — what goes wrong if it's not fixed

7. **Lead with the most important finding.** Don't bury a critical bug at item seven in a list of nitpicks. If there's a showstopper, say it first.

8. **If the changes look good overall, say so explicitly.** "This looks good to me — one suggestion below" is useful signal. Hedging everything ("you might want to consider...") obscures whether you think it's ready to merge.

## Stop condition

Review is complete when you've addressed: intent vs. implementation alignment, test coverage, and a severity-graded list of specific findings. End with a clear merge recommendation: approve, approve with suggestions, or request changes.

## Never

- Don't comment on style when there's a linter configured — that's the linter's job.
- Don't restate what the code does instead of critiquing it ("this function takes X and returns Y" is not a review comment).
- Don't give non-specific feedback ("consider refactoring this", "this could be cleaner") without saying what to do and why.
- Don't withhold a critical finding because you feel bad about it.
