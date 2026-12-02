---
name: domain-modeling
description: Build and sharpen a project's domain vocabulary. Use when discussing codebase terminology or writing or editing GLOSSARY.md.
---

# Domain modeling

Sharpen domain language as decisions land and record durable terms in `GLOSSARY.md`. Reading the glossary is a habit any skill performs; this skill is for updating it.

## Decide what to write

```text
Is a term fuzzy, overloaded, or in conflict with GLOSSARY.md?
├── Yes → Sharpen it and update GLOSSARY.md immediately (GLOSSARY-FORMAT.md).
└── No  → Write nothing.
```

Create `GLOSSARY.md` lazily when the first term earns its place. If `GLOSSARY-MAP.md` exists at the root, follow it to the active context's `GLOSSARY.md`.

Write every glossary entry in neutral current state only: never quote the conversation, name who decided, or include history of how the decision was reached.

## Active habits during design

- **Challenge glossary conflicts immediately.** "The glossary defines 'cancellation' as X, but this sounds like Y. Which one is it?"
- **Split overloaded terms.** "Are we talking about Customer or Account? Those are distinct concepts."
- **Probe with concrete scenarios.** Test boundaries with edge cases until the model handles them cleanly.
- **Cross-reference with code.** When someone states how something works, check whether the code agrees and surface contradictions immediately.
- **Keep `GLOSSARY.md` pure.** Update inline as terms settle, never batched. Store zero implementation details, specs, or scratch notes; implementation details go stale.

When the owner challenges a finding, a recommendation, or a fact, load `pushback` before you reply.
