# Pending executions

| Observed state | Action | Resume or completion condition |
|---|---|---|
| One-shot command still active | Retain its terminal ID and pause the phase for the completion/input notification. Follow the tool's permitted follow-up mechanism without polling; empty output alone does not establish a hang. | Record the exit result when notified, or handle the reported input prompt. |
| Requested service still active | Record `RUNNING (background)` with its terminal ID. Process activity alone does not establish service readiness. | Continue only entries whose prerequisites are satisfied; report readiness as unknown unless evidenced. |
| Input required | Use the available input workflow, one prompt at a time. When an answer is missing, ask the caller; if input tools are unavailable, report the blocked interaction. Secrets must be entered directly by the user, not relayed through the agent. Input tools answer prompts, not new commands. | After the answer, read the next reported state before responding again. |
| Reported unresponsive or caller's stopping condition reached | Stop the phase and report the terminal ID and available evidence. Terminate only the identified execution when authorized; spawn no replacement shell or diagnostic probe. | Record the stopped execution and account for the remaining unexecuted entries. |
