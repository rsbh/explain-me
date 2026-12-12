---
name: flow
description: Explain the data flow of a feature, request, or entry point at a chosen level (beginner, intermediate, advanced).
argument-hint: <feature or entry point> [beginner|intermediate|advanced]
disable-model-invocation: true
---

Explain the data flow for: $ARGUMENTS
(If the target above is empty or literally "$ARGUMENTS", use the target from the user's message.)

Read the actual code before explaining. Never guess. Cite `file:line`.

## Level

Take the level from the arguments or the user's message: `beginner`, `intermediate`, or `advanced` (or `b`, `i`, `a`). If none is given, use `intermediate`. Start the answer with the level used, e.g. `Level: intermediate`.

- **beginner**: knows nothing about the topic. Define every term the first time it appears: language syntax, library, pattern, domain idea. Use plain words and small analogies. Say *why* each thing is there, not only *what* it does. No unexplained jargon.
- **intermediate**: knows programming and similar tools, but not this language, framework, or codebase (e.g. knows Go or Java, not Rust). Skip general programming basics. Explain what is specific here: syntax, idioms, library behavior, project conventions. Compare to common equivalents in other languages (e.g. "like Go's `defer`"). If the user says what they know, compare to that.
- **advanced**: knows the language and domain, or already works on this code. Skip basics entirely. Focus on non-obvious behavior, design choices, invariants, edge cases, performance, concurrency, and risks. Be terse.

## Output

1. **Entry point**: route, handler, event, job, or CLI command
2. **Each hop**: input → transforms → calls → storage/external → output
3. **Diagram**: Mermaid `sequenceDiagram` of the path
4. **Notes**: validation, error paths, async/queues, retries, side effects

Style: one-line summary first, then details. Short bullets. Snippets only when needed.
