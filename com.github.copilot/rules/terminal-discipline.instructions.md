---
name: Terminal Discipline
description: "Execution contract for terminal commands — one plain command per call, with closed-loop hang handling. For reading spilled results, see agent-output-hygiene."
---

# Terminal Discipline

Each terminal call carries exactly one **plain command** — a single verb with arguments, no shell operators. This is the one rule; everything below follows from it.

## What a plain command looks like

One command, no operators: `dotnet build`, `npm test`, `git log --oneline -5`.

Shell operators make it not plain — these turn one call into an unattributable blob that wedges the terminal:
- Pipes and redirects: `|`, `>`, `>>`, `2>&1`
- Chaining: `;`, `&&`, `||`
- Loops and backgrounding: `for`, `while`, `&`
- Wrapping: `bash -lc '…'`, `sh -c '…'`

A phase of N commands is N calls, serial.

## Caller's command

Run the caller's command — but only if it's a **plain command** (one verb, no operators). If the caller hands you a composite command (pipes, chains, redirects), split it into multiple plain calls. Do not execute the composite as one blob, and do not alter the command's semantic intent.

**No probes.** Never invent diagnostic commands (`echo`, `ls`, `ps`, "is the terminal alive?") on your own. A stalled command is handled by the hang loop below, not by a probe.

## Hang loop (closed)

Every branch ends with a **recorded result**, never a new probe. A non-zero exit code is a normal result, not a hang.

1. **Sync** (result inline) → capture, distill, next command.
2. **Background** (moved to background) → read with `getTerminalOutput`, at most **2 attempts**:
   - Output present + meant to keep running (server / watcher) → record Terminal ID, mark `RUNNING (background)`, continue.
   - No output + should have finished → `killTerminal`, mark `FAILED (hung)`, stop phase, report.
3. **Terminal unresponsive** → mark `FAILED (terminal unresponsive)`, stop phase, report. Spawn no replacement shell.
