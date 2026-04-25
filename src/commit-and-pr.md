---
name: commit-and-pr
description: Use when ready to commit work and open a pull request. Triggers on "commit this", "open a PR", "ship this", "push and PR", or when implementation is complete and verified.
---

## Overview

A commit is a permanent record and a PR is a request for human review. Both deserve care. A good commit message and PR description pay dividends in debugging, bisecting, and onboarding for years after the code is written.

## Steps

1. **Run tests and linter before committing.** `npm test && npm run lint`, `pytest && ruff check .`, `go test ./... && golangci-lint run` — whatever the project uses. Do not commit code that fails tests or has linter errors.

2. **Run `git status` and review exactly what you're about to commit.** Look for:
   - Debug code or `console.log` / `print` statements left in
   - Scratch files or temporary files
   - Files that shouldn't be committed (`.env`, secrets, build artifacts)
   - Unintended changes in unrelated files

3. **Write a commit message in imperative mood, present tense.** The subject line should complete the sentence "If applied, this commit will ___". Examples:
   - `Add retry logic to the Stripe webhook handler`
   - `Fix off-by-one error in pagination cursor calculation`
   - `Remove deprecated /v1/users endpoint`
   
   Keep the subject under 50 characters. Add a body (separated by a blank line) if the *why* isn't obvious from the subject. The body explains motivation, not mechanics.

4. **Stage deliberately.** Use `git add -p` to review hunks, or stage specific files. Avoid `git add .` on large changesets — you'll commit things you didn't intend to.

5. **Push to a branch, not main.** Name the branch descriptively: `fix/stripe-webhook-retry`, `feat/user-export`, `chore/remove-v1-endpoint`. Never push directly to `main` or `master` unless the repo explicitly uses trunk-based development with that expectation.

6. **Open a PR with:**
   - A clear title that matches the commit subject
   - A description with: what changed, why it changed, how to test it
   - Screenshots or recordings if there are UI changes
   - Any caveats, follow-up work, or known limitations

7. **Wait for CI before requesting review.** If the repo has CI, let it run. Address failures before pinging reviewers — don't waste their time on a build that can't pass.

## Stop condition

Done when: tests pass, a meaningful commit message is written, the branch is pushed, and the PR is open with a real description. CI green is required before requesting review.

## Never

- Don't commit with a message of just "fix", "WIP", "changes", "update", or "misc".
- Don't force-push to `main` or `master`.
- Don't open a PR with no description unless it's a trivial one-liner with a self-evident title.
- Don't commit generated files, build artifacts, or anything in `.gitignore`.
