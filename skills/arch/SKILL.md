---
name: arch
description: Explain the architecture of a repo, package, or folder.
argument-hint: [path]
disable-model-invocation: true
---

Explain the architecture of: $ARGUMENTS (default: repo root)
(If the target above is empty or literally "$ARGUMENTS", use the target from the user's message, else the repo root.)

Read the actual code before explaining. Never guess. Cite `file:line` or paths.

1. **Purpose**: one line on what the system does
2. **Layers/modules**: each one and its responsibility
3. **Diagram**: Mermaid `flowchart` of components and dependencies
4. **Patterns**: DI, pub/sub, repository, CQRS, etc. (only if present)
5. **Start here**: 3–5 key files to read first

Style: one-line summary first, then details. Short bullets.
