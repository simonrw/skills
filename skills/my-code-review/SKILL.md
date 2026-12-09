---
name: my-code-review
description: "Deeper review that wraps the code-review skill: runs it in one subagent and a second subagent that checks the change against recent edits to the same files and why the replaced code existed, then merges both into one prioritized list of actionable fixes. Use when the user asks for my-code-review or a context-aware review with a single action list."
---

Call the `code-review` skill in a subagent.

In another subagent, review the change in the context of the codebase rather than the diff alone: look for conflicts with recent changes to the edited files, and for why the code being replaced was there in the first place. Look for conflicts with recent changes to the files that have been edited. Look for motivation for why the code being replaced was there in the first place. Try to understand the change IN CONTEXT with the codebase, not in isolation.

When subagents have finished, collect their responses, filter out minor nitpicks and present a single list of actionable next steps in descending priority order with
* justification on why the issue is worth changing
* what to implement to resolve the issue
