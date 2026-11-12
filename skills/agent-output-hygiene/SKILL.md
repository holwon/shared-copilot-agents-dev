---
name: agent-output-hygiene
description: "Tool output. Use before requesting potentially large results, when a result is replaced by a spill-file path, or when output is truncated."
user-invocable: false
---

# Agent Output Hygiene

## 1. Bound new requests

When preparing a request, scope it with native range, path, field, count, or pagination controls. Prefer separate bounded results over one oversized result. For Git requests, read [Git output](references/git-output.md). If controls are unavailable or the caller supplied an exact command, preserve the operation and handle its returned result. When handling an existing result, start at step 2 instead.

**Done:** available scope controls are applied without changing the requested operation, with a continuation path if the task requires complete coverage.

## 2. Recover evidence

Use the existing result. If the host returned a spill-file path, read [spill files](references/spill-files.md). For truncation without a readable artifact, narrow the next request or report the missing coverage rather than repeat the identical query.

**Done:** the evidence needed for the answer is readable, or the inaccessible/truncated portion is explicitly identified.

## 3. Distill

Return the requested findings and supporting evidence, not raw tool logs. Distill from the captured result rather than launching a command to format it. State any remaining coverage gap.

**Done:** every reported finding is supported by recovered content; incomplete coverage is not presented as exhaustive.
