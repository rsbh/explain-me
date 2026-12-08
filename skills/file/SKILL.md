---
name: file
description: Explain a single file: purpose, exports, logic, dependencies.
argument-hint: <file path>
disable-model-invocation: true
---

Explain the file: $ARGUMENTS
(If the target above is empty or literally "$ARGUMENTS", use the target from the user's message.)

Read the file and its importers before explaining. Never guess. Cite `file:line`.

1. **Purpose**: one line
2. **Exports**: what it exposes and who imports it
3. **Logic**: main sections, in order
4. **Dependencies**: imports, side effects, global state

Style: one-line summary first, then details. Short bullets.
