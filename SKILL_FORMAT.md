# Cursor Skill Format

A Cursor skill is a single Markdown file. It has two parts: YAML frontmatter and a Markdown body.

## Frontmatter

```yaml
---
name: skill-name
description: When to invoke this skill — written as a natural-language trigger description.
---
```

**`name`** — A short, kebab-case identifier. Used for logging and display. Should match the filename.

**`description`** — This is the most important field. Cursor uses it to decide whether to invoke the skill for a given task or session. Write it as a plain-English description of when the skill applies. Include: canonical phrases the agent or user might say, types of tasks, and any important negative cases (when *not* to invoke). The more specific, the better — vague descriptions cause false positives.

## Body

The body is the instructions the agent follows when the skill is invoked. Write it as a numbered workflow or a structured set of steps. Use plain Markdown: headings, numbered lists, code blocks.

Think of the body as briefing notes for a competent junior engineer who knows the tools but doesn't know your preferences. Don't assume context. Be explicit about:

- What to do first
- What to look for and what to do with it
- What output to produce and where to put it
- When to stop

## Best practices

**Be explicit about scope.** If the skill should only apply in certain project types or after certain conditions, say so. "This skill assumes a Node.js project with a `package.json`" is useful. Ambiguity leads to the skill being invoked in wrong contexts.

**Include stop conditions.** The most common agent failure mode is continuing past the point where a human would stop and verify. Every skill should say when the agent is done and what success looks like.

**Name the output.** Don't end a skill with "summarize findings" — say "write a summary to STDOUT with sections: What Changed, Issues Found, Recommendation."

**Avoid over-specification.** Skills are guides, not scripts. Leave room for judgment on things that genuinely require it. Micro-specify things that agents reliably get wrong if left to improvise.

**Test your skills.** Invoke them in a real session and read the output. Revise if the agent took a wrong turn or missed a step.

## Skeleton

```markdown
---
name: your-skill-name
description: Use when [specific condition]. Triggers on [phrases or task types]. Do not trigger on [anti-patterns or exclusions].
---

## Overview

One sentence on what this skill does and why.

## Steps

1. First thing to do — be concrete about what to read, run, or check
2. Second step — include commands or file paths where applicable
3. Decision point — if X, do Y; if Z, do W
4. Produce output — describe exactly what to write and where

## Stop condition

[When is the skill complete? What does done look like?]

## Never

- Don't do this thing agents commonly do wrong
- Don't declare success without verifying X
```
