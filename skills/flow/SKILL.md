---
name: flow
description: Explain the data flow of a feature, request, or entry point.
argument-hint: <feature or entry point>
disable-model-invocation: true
---

Explain the data flow for: $ARGUMENTS
(If the target above is empty or literally "$ARGUMENTS", use the target from the user's message.)

Read the actual code before explaining. Never guess. Cite `file:line`.

1. **Entry point**: route, handler, event, job, or CLI command
2. **Each hop**: input → transforms → calls → storage/external → output
3. **Diagram**: Mermaid `sequenceDiagram` of the path
4. **Notes**: validation, error paths, async/queues, retries, side effects

Style: one-line summary first, then details. Short bullets. Snippets only when needed.
