---
name: terminal-discipline
description: "Terminal phases. Use when preparing a command handoff, executing commands, or handling an unfinished execution."
user-invocable: false
---

# Terminal Discipline

For follow-up, resume step 2 with the recorded command and terminal ID.

## 1. Prepare

A **plain command** is one executable with arguments, without shell composition or shell wrappers. Preserve the supplied command's arguments. Split a composite only when order, dependencies, working directory, and data flow remain intact; otherwise report `BLOCKED`. Stay within the caller's scope rather than adding diagnostic probes.

**Done:** every entry is a plain command with its dependencies and intended lifetime identified (one-shot or persistent service), or the phase is blocked before execution. When preparing a delegation, hand off the phase and stop; the executor continues at step 2.

## 2. Execute

Call the Skill tool with "agent-output-hygiene" for bounded output and result recovery. Execute entries serially under the terminal tool's mode and notification contract. A non-zero exit is a command failure, not a hang; continue only where dependencies permit. If execution is still active, needs input, or is reported unresponsive, read [pending executions](references/pending-executions.md).

**Done:** each started command has a recorded exit, intentional service state, pending follow-up, or evidenced stopping/blocking condition.

## 3. Report

Use the caller's requested format. Account for every entry, including commands not run and why; include terminal IDs for active executions and keep unknown exit codes explicit.

**Done:** all entries are accounted for. A waiting one-shot command leaves the phase paused, not complete.
