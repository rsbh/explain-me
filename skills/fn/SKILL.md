---
name: fn
description: Explain a function or class: inputs, outputs, logic, callers.
argument-hint: <function or class name>
disable-model-invocation: true
---

Explain the function/class: $ARGUMENTS
(If the target above is empty or literally "$ARGUMENTS", use the target from the user's message.)

Find its definition and usages before explaining. Never guess. Cite `file:line`.

1. **What**: one line
2. **Signature**: inputs → output, types, edge cases
3. **Logic**: step by step
4. **Relations**: callers and callees (for a class: key methods, state, inheritance)
5. **Gotchas**: mutation, thrown errors, complexity, concurrency

Style: one-line summary first, then details. Short bullets.
