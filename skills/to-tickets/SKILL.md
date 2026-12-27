---
name: to-tickets
description: Ticket graph cutting. Split an approved spec into vertical tracer-bullet tickets with surface ownership and blocking edges. Use when an approved spec needs implementation tickets.
---

# To tickets

Cut an approved spec into tracer-bullet vertical slices, each declaring the surface it owns and its blocking edges, then publish them to Linear.

Read `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md` first, and ask the owner if either is missing. Use the `rata` CLI for every Linear operation per `docs/agents/issue-tracker.md`. Run `rata status` first and fix auth or link errors before continuing.

## Gate check

- **Inside a mission.** Run only on Feature or Fog, **after** the scope and spec gate is approved (plus Fog decision gates). If the gate is pending, stop and ask because cutting tickets from an unapproved spec multiplies unapproved work. Change, Bug, and Trivial skip ticket graph cutting.
- **Standalone.** The owner's request is the approval, and the published spec is the source.

## Process

### 1. Gather context and surfaces

Work from the conversation or fetch the named Linear spec or issue. Explore the codebase if not already done to map affected modules, routes, schemas, commands, and prefactoring seams. Match terminology to the names already in the codebase.

### 2. Cut the slices

Follow these rules unless the work is a wide refactor.

- **Cut vertically.** Each slice cuts a thin, working path across all layers (schema, logic, API/UI, tests) so it is demoable and verifiable on its own.
- **One fresh context window.** Size each ticket so one session can build, test, and verify it cleanly.
- **Disjoint surface ownership.** Name the module, route, schema, or command each ticket owns. If two ready tickets edit the same surface, add a blocking edge and stack them. Parallel edits to one surface create merge conflicts.
- **Prefactor first.** Put enabling refactors in an earlier blocking ticket so behavior changes stay legible.
- **Honest blocking edges.** Add an edge only when one ticket genuinely needs another's interface or surface. A ticket with one blocker stacks on the blocker's branch. A ticket with multiple blockers waits until all but one merge, then stacks on the last. Stack order equals merge order.

**Wide refactors.** When one mechanical change (renaming a column, retyping a shared symbol) breaks too many call sites for any vertical slice to stay green, use **expand, migrate, contract**.

1. **Expand.** Add the new form beside the old so CI stays green.
2. **Migrate.** Move callers in batches sized by blast radius (package or directory), each ticket blocked by Expand.
3. **Contract.** Delete the old form once zero callers remain, blocked by every Migrate batch.

If batches cannot stay green individually, share one integration branch blocking a final integrate-and-verify ticket.

### 3. Present the graph (Tickets gate)

Show the owner a numbered list with:

- **Title.** Short plain name
- **Surface owned.** Module, route, schema, or command
- **Blocked by.** Prerequisites (or none)
- **Delivers.** End-to-end verifiable behavior

Ask whether granularity, blocking edges, surface splits, and stack/merge order look right. Present the gate using the one-decision-per-message calls format with a clear pick and plain Markdown in place of question widgets. Iterate until the owner approves the graph. Record the approval date and neutral decision in the mission record's Tickets gate, leaving out quoted words, decider names, and history so later sessions read a settled decision.

### 4. Publish

Publish in dependency order (blockers first) so real IDs exist before wiring edges. Leave the parent spec issue unchanged and open.

Create each ticket in Linear as a child issue of the spec with `Ready For Agent` unless instructed otherwise, and wire native blocking edges. Use the `rata` CLI for every Linear write per `docs/agents/issue-tracker.md`.

Keep specific file paths and code snippets out of ticket bodies because they go stale. One exception is a trimmed prototype snippet that captures a decision sharper than prose, marked as coming from a prototype.

### Template

```markdown
## Parent

<Link to parent spec issue; omit if standalone.>

## What to build

<End-to-end behavior from the owner's perspective.>

## Surface owned

<Module, route, schema, or command.>

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

<Blocking ticket refs, or "None (can start immediately)". Omit when native blocking edges are set.>
```
