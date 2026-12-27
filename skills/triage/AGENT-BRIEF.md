# Writing agent briefs

An agent brief is a structured comment posted on a Linear issue when it moves to `Ready For Agent`. It is the authoritative specification an AFK agent works from. The original issue body and discussion are context. The brief is the contract.

The brief states what the agent builds and how the result is verified.

## Principles

### Durability over precision

The issue may sit in `Ready For Agent` for days or weeks, and the codebase changes in the meantime. Write the brief so it stays useful when files are renamed, moved, or refactored. Why: a path or line number describes today's tree, and the brief outlives it.

- Describe interfaces, types, and behavioral contracts.
- Name specific types, function signatures, or config shapes the agent looks for or modifies.
- Identify code by module, type, or service name in place of file paths, because paths go stale.
- Describe behavior in place of line numbers, because line numbers move with edits.
- State the behavior the brief must preserve in place of the current implementation structure, because the codebase changes.

### Behavioral, not procedural

Describe what the system does and let the agent choose how to implement it. The agent explores the codebase fresh and makes its own implementation decisions.

- State the contract: "The `SkillConfig` type accepts an optional `schedule` field of type `CronExpression`."
- Replace implementation steps such as "Open src/types/skill.ts and add a schedule field on line 42."
- State observable behavior: "When the owner runs triage with no arguments, they see a summary of issues needing attention."
- Replace implementation steps such as "Add a switch statement in the main handler function."

### Complete acceptance criteria

The agent needs to know when it is done. Every agent brief carries concrete, testable acceptance criteria. Each criterion is independently verifiable.

- State a testable outcome: "Listing Linear issues with the `Needs Triage` label returns issues that have been through initial classification."
- Replace vague claims such as "Triage works correctly."

### Explicit scope boundaries

State what is out of scope. This keeps the agent focused on the requested change.

## Template

```markdown
## Agent Brief

**Category:** Bug / Improvement / Feature
**Summary:** one-line description of what needs to happen

**Current behavior:**
Describe what happens now. For bugs, this is the broken behavior.
For Improvements and Features, this is the status quo the request builds on.

**Desired behavior:**
Describe what happens after the agent's work is complete.
Name the edge cases and error conditions.

**Key interfaces:**
- `TypeName`: what changes and why
- `functionName()` return type: what it returns now and what it returns after the change
- Config shape: any new configuration options

**Acceptance criteria:**
- [ ] Specific, testable criterion 1
- [ ] Specific, testable criterion 2
- [ ] Specific, testable criterion 3

**Out of scope:**
- Thing that must not be changed or addressed in this issue
- Adjacent feature that might seem related but is separate
```

See [AGENT-BRIEF-EXAMPLES.md](AGENT-BRIEF-EXAMPLES.md) for worked Bug, Improvement, Feature, and PR briefs, plus a counterexample.
