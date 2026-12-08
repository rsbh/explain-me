---
name: file
description: Explain a single file line by line at a chosen level (beginner, intermediate, advanced).
argument-hint: <file path> [beginner|intermediate|advanced]
disable-model-invocation: true
---

Explain the file: $ARGUMENTS
(If the target above is empty or literally "$ARGUMENTS", use the target from the user's message.)

Read the file and its importers before explaining. Never guess. Cite `file:line`.

## Level

Take the level from the arguments or the user's message: `beginner`, `intermediate`, or `advanced` (or `b`, `i`, `a`). If none is given, use `intermediate`. Start the answer with the level used, e.g. `Level: intermediate`.

- **beginner**: knows nothing about the topic. Define every term the first time it appears: language syntax, library, pattern, domain idea. Use plain words and small analogies. Say *why* each thing is there, not only *what* it does. No unexplained jargon.
- **intermediate**: knows programming and similar tools, but not this language, framework, or codebase (e.g. knows Go or Java, not Rust). Skip general programming basics. Explain what is specific here: syntax, idioms, library behavior, project conventions. Compare to common equivalents in other languages (e.g. "like Go's `defer`"). If the user says what they know, compare to that.
- **advanced**: knows the language and domain, or already works on this code. Skip basics entirely. Focus on non-obvious behavior, design choices, invariants, edge cases, performance, concurrency, and risks. Be terse.

## Output

1. **Purpose**: one line
2. **Exports**: what it exposes and who imports it
3. **Line by line**: see below
4. **Dependencies**: imports, side effects, global state
5. **Recap**: 2–4 bullets on how the pieces fit together

## Line by line

Walk the code top to bottom. For each line, or a small group of lines that do one thing (an import block, a short struct, a guard clause), show the line numbers and the code, then explain it at the chosen level:

**L12–14**
```<lang>
<the code>
```
<explanation>

- Cover every line. Do not replace a section with a summary.
- Skip only blank lines and lone closing braces/brackets.
- Group more at `advanced`, less at `beginner` (one line at a time where it helps).

Style: one-line summary first, then details. Short bullets outside the line-by-line section.
