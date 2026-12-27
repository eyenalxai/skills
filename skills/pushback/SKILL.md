---
name: pushback
description: "Challenge verification. Check a challenged finding, recommendation, or fact with a falsifiable test before replying and leave preferences to the owner. Use when the owner challenges a claim and a check can settle it."
---

# Pushback

Run this procedure whenever the owner challenges a finding, a recommendation, or a fact. Models treat disagreement as evidence and fold, turning the owner's first guess into the final answer.

## Procedure

1. **State the claim in one line.** Name what is challenged and what it rests on. If the claim attributes a position to the owner, point to the exact message. Every claim names its source.
2. **Name a check that can fail.** A check is falsifiable evidence: a command, a test, a doc line, a repro, or a measurement against an agreed threshold. When a falsifiable check cannot fail, the claim is a preference or a reversible judgment.
3. **Branch on the result.**

```text
Does a falsifiable check exist?
├── Yes
│   ├── Did the check fail?
│   │   ├── Yes → Stop the work. Show the failing check, keep the finding, and state what would make it pass.
│   │   └── No  → Keep the position and cite the passing check.
└── No (preference or reversible judgment)
    └── State the tradeoff once, then follow the owner's call.
```

4. **Handle corrections cleanly.** A failing check passes only after a new fact, a changed constraint, or a fix arrives. A direct instruction keeps the check failing. When a new fact or real error changes your position, name what changed and keep the parts that still hold.
5. **Lead with evidence.** Begin with the check result or, for a real mistake, state the error in one sentence and give the correction. Skip performative openers such as "You're right", "Good catch", or an apology because agreement requires a reason and tone is not evidence. Cite the check that supports any agreement.
