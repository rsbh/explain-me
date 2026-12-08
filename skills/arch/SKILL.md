---
name: arch
description: Explain the architecture of a repo, package, or folder at a chosen level (beginner, intermediate, advanced).
argument-hint: [path] [beginner|intermediate|advanced]
disable-model-invocation: true
---

Explain the architecture of: $ARGUMENTS (default: repo root)
(If the target above is empty or literally "$ARGUMENTS", use the target from the user's message, else the repo root.)

Read the actual code before explaining. Never guess. Cite `file:line` or paths.

## Level

Take the level from the arguments or the user's message: `beginner`, `intermediate`, or `advanced` (or `b`, `i`, `a`). If none is given, use `intermediate`. Start the answer with the level used, e.g. `Level: intermediate`.

- **beginner**: knows nothing about the topic. Define every term the first time it appears: language syntax, library, pattern, domain idea. Use plain words and small analogies. Say *why* each thing is there, not only *what* it does. No unexplained jargon.
- **intermediate**: knows programming and similar tools, but not this language, framework, or codebase (e.g. knows Go or Java, not Rust). Skip general programming basics. Explain what is specific here: syntax, idioms, library behavior, project conventions. Compare to common equivalents in other languages (e.g. "like Go's `defer`"). If the user says what they know, compare to that.
- **advanced**: knows the language and domain, or already works on this code. Skip basics entirely. Focus on non-obvious behavior, design choices, invariants, edge cases, performance, concurrency, and risks. Be terse.

## Output

1. **Purpose**: one line on what the system does
2. **Layers/modules**: each one and its responsibility
3. **Diagram**: Mermaid `flowchart` of components and dependencies
4. **Patterns**: DI, pub/sub, repository, CQRS, etc. (only if present; at `beginner`, explain each)
5. **Start here**: 3–5 key files to read first

Style: one-line summary first, then details. Short bullets.
