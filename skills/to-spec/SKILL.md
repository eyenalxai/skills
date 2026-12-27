---
name: to-spec
description: Spec drafting. Synthesize settled decisions into a concise spec and publish it to the tracker after the gate without re-interviewing. Use when a mission needs a spec from the current conversation.
---

# To spec

Synthesize the settled discussion and codebase understanding into a spec. Treat settled decisions as closed because requirements grilling already resolved them, and re-interviewing reopens them.

Read `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md` first, and ask the owner if either is missing. Use the `rata` CLI for every Linear operation per `docs/agents/issue-tracker.md`. Run `rata status` first and fix auth or link errors before continuing.

## Process

1. **Confirm repo context.** Explore the codebase if not already done. Match terminology to the names already in the codebase. Apply API and module boundary design, including its six lenses, when settling module, schema, or API interface decisions.
2. **Pick testing seams.** Prefer an existing seam over a new one, and place seams as high as possible (ideally one seam across the codebase). Record them in **Testing Decisions**. Let the scope and spec gate cover seam approval so seams need only one gate.
3. **Draft the spec** with the template below in neutral current-state language. Describe what is true now, leaving out conversation quotes, decider names, and history so the spec stands as a self-contained current-state contract.
4. **Gate and publish.**
   - **Inside a mission.** Keep the spec as a draft in conversation until the scope and spec gate is approved, presenting the gate using the one-decision-per-message calls format. After approval, publish it to Linear with the `Ready For Agent` label so triage is already complete. On a Feature, append the mission record sections (status, scope, phase, goal, exit, problem, flow, gates, session plan, references, decisions, rejected options, outputs, follow-ups, and next step) to this same issue so the spec issue is the single work item record. Create one issue only. On a Fog, the map is the record. Publish the spec as a separate issue and link it from the map.
   - **Standalone.** Treat the owner's request to write and publish the spec as approval.

## Spec template

```markdown
## Problem Statement

The problem from the owner's perspective.

## Solution

The solution from the owner's perspective.

## User Stories

One story per in-scope actor and outcome:

1. As an <actor>, I want <capability>, so that <benefit>.

Move any untestable story to Out of Scope. Keep every story inside the agreed scope because tickets are cut directly from these stories.

## Implementation Decisions

Settled technical decisions:
- modules to build or change
- interface, schema, and API contract changes
- architectural and interaction decisions

Keep specific file paths and code snippets out of this section because they go stale. One exception is a trimmed prototype snippet that captures a decision sharper than prose (state machine, reducer, schema, type shape), marked as coming from a prototype.

## Testing Decisions

- external behaviors tests must check rather than internals, so refactors keep tests valid
- approved seams and modules under test
- existing test prior art in the codebase

## Out of Scope

Excluded items with the reason for each, plus any rejected options so rejected options stay closed instead of resurfacing as tickets.

## Further Notes

Remaining constraints or context an implementer needs.
```

## Check before publishing

- [ ] Every problem in Problem Statement maps to a solution.
- [ ] Every in-scope actor and outcome has a testable User Story.
- [ ] Every Testing Decision names an approved seam.
- [ ] File paths and code snippets stay out, except trimmed prototype decision shapes.
- [ ] Every rejected option is recorded in Out of Scope (or mission Rejected options) with its reason.
- [ ] Neutral language that leaves out quotes, decider names, and history.

After publishing, use ticket graph cutting to split the spec into tickets.
