---
name: onboard-codebase
description: Use when starting work in an unfamiliar codebase, asked to understand a new repo, or when an agent needs to orient itself before making changes. Triggers on phrases like "understand this codebase", "what does this project do", "orient me", or starting a new task in a repo with no prior context.
---

## Overview

Orient to an unfamiliar codebase before making any changes. Skipping this step causes agents to make changes in the wrong place, break conventions, or duplicate existing functionality.

## Steps

1. **Read the README first.** Don't skim — read it fully. Note: what the project is, how to run it, any setup steps, any architecture notes.

2. **Check for CLAUDE.md or AGENTS.md.** If present, read these immediately and in full. They contain instructions written specifically for AI agents — follow them over any conflicting defaults.

3. **Check the package manifest for the tech stack.** Read `package.json`, `pyproject.toml`, `Gemfile`, `go.mod`, or equivalent. Note: runtime/language version, major dependencies, available scripts (`npm run dev`, `make test`, etc.).

4. **Map the directory structure.** Run `ls` on the root, then `ls` on any non-obvious directories. Build a mental map: where is application code, where are tests, where is config, where are build artifacts (and confirm they're gitignored).

5. **Find the entry point.** Look for `main.py`, `app.rb`, `src/index.ts`, `cmd/main.go`, `app/controllers/application_controller.rb`, or equivalent. If it's not obvious, check the start script in the manifest.

6. **Find and run the test command.** Run `npm test`, `pytest`, `go test ./...`, `bundle exec rspec`, or whatever the test command is. Establish a baseline: do tests pass? How many? This is your baseline to protect.

7. **Look for a Makefile, justfile, or Taskfile.** If present, read it — these often contain the canonical commands for dev, test, build, lint, and migration.

8. **Identify the 3–5 most important files.** Based on what you've seen, identify the files that define the core data model, the main request handler or entry logic, and the primary test file. Read them.

9. **Produce an orientation summary** with these sections:
   - **What it does**: one paragraph
   - **Tech stack**: language, runtime, key libraries
   - **How to run it**: dev server command, test command
   - **Where things live**: map of major directories and what's in them
   - **Key files**: the 3–5 files that matter most and why

## Stop condition

Do not start making code changes until you have completed the orientation summary. If you can't answer "what does this project do" and "where do I make a change to X", you are not oriented yet.

## Never

- Don't assume you know the project from its name or tech stack — read it.
- Don't start editing files to "see what happens."
- Don't skip CLAUDE.md or AGENTS.md if they exist.
