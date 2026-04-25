# agent-skills

A curated collection of Cursor skills for AI coding agent workflows.

Cursor skills are Markdown files with YAML frontmatter that tell a Cursor agent *when* to invoke a particular workflow and *how* to carry it out. When an agent session begins or a task is described, Cursor reads the `description` field from each skill file and invokes the matching skill automatically if the trigger matches. The body of the file is the actual instructions the agent follows — concrete, step-by-step, written the way you'd brief a competent junior engineer.

A shared library of skills is useful because good workflows are hard to write and easy to forget. Rather than each project reinventing how to review a PR, run evals, or debug a failure, you capture the workflow once, refine it over time, and reuse it everywhere.

## Using a skill

Copy the `skills/` directory into your project's `.cursor/skills/` folder:

```bash
cp -r agent-skills/skills/ your-project/.cursor/skills/
```

Or, if you're distributing skills via a Cursor plugin, reference the directory in your plugin manifest. Cursor scans all `.md` files under `.cursor/skills/` at session start and makes them available to agents automatically — no explicit invocation needed.

## Skills in this collection

| Skill | Triggers on | Description |
|---|---|---|
| `onboard-codebase` | "understand this codebase", "orient me", starting work in a new repo | Orient to an unfamiliar codebase before making any changes |
| `pr-review` | "review this PR", "review this diff", given a diff to analyze | Rigorous pull request review with severity-graded findings |
| `run-evals` | "run the evals", "benchmark this", "has this regressed" | Structured evaluation workflow with before/after comparison |
| `smoke-test` | "run smoke tests", "check nothing broke", after significant changes | Verify the app still works before committing |
| `debug-systematically` | stack traces, "why is this failing", "fix this bug" | Root-cause debugging with hypothesis-first discipline |
| `commit-and-pr` | "commit this", "open a PR", "ship this" | Commit with a real message and open a well-described PR |
| `record-session` | "record this session", "save what we did", end of long agentic task | Capture tool calls, artifacts, and outcomes for auditing |
| `write-tests` | "write tests for this", "add tests", "improve coverage" | Write behavior-focused tests with meaningful coverage |

## Format

Skills follow a simple two-part structure: YAML frontmatter with `name` and `description`, followed by a Markdown body with the instructions the agent follows. See [SKILL_FORMAT.md](SKILL_FORMAT.md) for the full specification and a skeleton example.

## Status

These are working skills used in production Cursor projects.
