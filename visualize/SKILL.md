---
name: visualize
description: Draw a flow or process as a decision table, state diagram or sequence diagram.
argument-hint: "[flow or process]"
disable-model-invocation: true
---

Help me see how this works: $ARGUMENTS

Read the real code or spec first, then pick what fits:

- **Decision table** when the outcome depends on a mix of conditions. Use a Markdown table.
- **State diagram** when something moves between statuses. Use a `mermaid` code block.
- **Sequence diagram** when several parts talk to each other in order. Use a `mermaid` code block.

Use one unless a second shows something the first can't. Use real names, include the failure paths, and keep it small enough to read at a glance. Tell me about any gaps or cases nothing handles.
