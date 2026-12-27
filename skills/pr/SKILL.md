---
name: pr
description: "Shape a pull request body with gate status, visual summary, evidence, unlock, and merge danger. Use when opening or updating a PR body for a single PR or stack."
metadata:
  credits:
    author: Dex Horthy
    organization: Humanlayer
    url: "https://github.com/humanlayer/humanlayer"
---

# PR body shaping

Write a crisp, high-signal PR body that lets the owner review and decide the merge fast. This capability owns the GitHub PR body. For the chat handback use the PR walkthrough capability.

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## Check the authorizing gate first

Read the authorizing record (if one exists) and determine which gates authorize this change. Feature or Fog needs the scope and spec gate plus the tickets gate and any fog decision gates. Change, Bug, and Trivial need the scope and understanding gate.

Branch on status. When all authorizing gates are approved, state gate outcomes neutrally in `## Why`, and merge approves the PR gate. When any authorizing gate is pending, open the PR as a **draft**, label it a **proposal** in `## Why`, state current gate status neutrally, and note in Merge Danger that merging acts as a decision rather than a second approval.

Rules for every PR body. State current state only in neutral, general language drawn from records and artifacts. For large changes governed by a rule plus file pattern, state the rule and pattern rather than a per-file list. Use terms from the codebase and lead with substance. End with `Closes <issue>` if the PR finishes the issue, or `Refs <issue>` if it stays open.

## Stacked PRs

When work splits into dependent layers, target the bottom PR at `main` (or the work item's base commit) and each layer above at the branch beneath it so GitHub renders only that layer's diff. A stack shares the work item's authorizing gates, and merging each layer bottom-up approves that layer's PR gate. In `## Why`, note the layer's position and link the PR below. In `## What this unlocks`, name the next layer or capability. Use `Closes <issue>` on the PR that finishes its ticket or change, and `Refs <issue>` on lower layers that leave the issue or parent spec open.

## Template

```markdown
## Why

<Problem in plain terms, route taken, alternative rejected (or `no alternative: <reason>`), link to issue or work record, and neutral gate status.>

## Summary

<Smallest visual that makes the change obvious: diagram, tree, or diff sketch.>

## Evidence

- **Before:** <screenshot, command output, or failing test>
- **After:** <screenshot, command output, or passing test>

## What this unlocks

<Concrete next capability, ticket, or decision.>

## Merge Danger

**Door:** <one-way | two-way>
<Optional one-line note on rollback cost.>

**Blast Radius:** <one-word scope, e.g. Local | API | Schema | Consumers>
<Potential ramifications plus gate risk: second approval vs unapproved decision.>
```

- **Evidence:** use screenshots for visual changes when supported, otherwise paste concise execution output or before/after test results. **Door:** two-way = cheap to revert. One-way = destructive, schema/data migration, or hard-to-reverse contract change.

## Owner handback

Use the PR walkthrough capability for the chat handback, presenting stack layers bottom-up in merge order. Keep head SHAs in the PR because the owner decides the merge while the SHA stays in the PR for reference. Done when every template section is filled from records and evidence, gate status is neutral, and the handback uses the PR walkthrough capability.
