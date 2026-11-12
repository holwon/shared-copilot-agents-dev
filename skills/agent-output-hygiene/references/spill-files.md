# Spill files

- Read the exact returned path with the file-read tool, in bounded ranges. A path is a handle to the result, not the result itself.
- Continue through the same artifact only as needed for the requested evidence. An insufficient excerpt does not justify re-running the producing command.
- Use file reads, never a shell read: shell output can spill again and create a recovery loop.
- If no file-read tool is available or the artifact is inaccessible, report the path and limitation and request a narrower scope.
- A repeated read failure with no new evidence ends recovery. Report the gap instead of cycling through the same failure.
