---
name: record-session
description: Use when an agent session involves significant tool use and should be captured for auditing, sharing, or replay. Triggers on "record this session", "save what we did", "create a session log", or at the end of a long agentic task.
---

## Overview

Agent sessions that involve consequential tool use — writing files, running commands, calling external APIs — should be recorded so they can be audited, debugged, and shared. A session record is the difference between "the agent did something" and "here's exactly what it did and why."

## Steps

1. **Identify the session context:**
   - What was the task description (from the user prompt or ticket)?
   - Which agent or model handled it?
   - What time did it start and end?
   - Which repository or project was it working in?

2. **Collect the events.** Enumerate all significant actions taken during the session:
   - Tool calls made (name, input, output summary)
   - Files read (path, why it was read)
   - Files written or modified (path, what changed)
   - Shell commands run (command, exit code, output summary)
   - External API calls made (endpoint, response status)

3. **Identify artifacts.** List any files that were created or materially modified as outputs of the session. These are the deliverables.

4. **Write a session summary** covering:
   - **Task**: what was asked
   - **What was accomplished**: what was actually done
   - **Files changed**: list of paths and brief description of changes
   - **Commands run**: list with outcomes
   - **Errors encountered**: any failures, and whether they were resolved
   - **Open questions**: anything that wasn't resolved or needs follow-up

5. **Store the record.** Write to `records/` directory using the naming format `session-YYYYMMDD-NNN.json` where NNN is a zero-padded sequence number (001, 002, ...). If a schema file exists at `records/schema/session-schema.json`, conform to it.

6. **Render the timeline** if tooling is available:
   ```bash
   python examples/render_timeline.py records/session-YYYYMMDD-NNN.json
   ```
   This produces a human-readable chronological view of the session.

7. **Report the record location** to the user: file path, summary of what was captured, and how to find it.

## Stop condition

Session recording is complete when the JSON record is written, the summary is accurate, and the file path is reported. If the records directory doesn't exist, create it.

## Useful for

- **Debugging agentic failures**: replay the session to find where it went wrong
- **Sharing work with teammates**: hand off a completed agentic task with full context
- **Auditing what an agent did**: understand whether the agent stayed in scope
- **Training data**: well-labeled session records are valuable eval examples
