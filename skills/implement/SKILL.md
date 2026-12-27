---
name: implement
description: "Single-ticket implementation. Build one approved ticket or change through test-first development, two-axis review, and PR handback. Use when one approved ticket or change is ready to build."
---

# Implement

Build one approved ticket or change and deliver a reviewable PR, or a small stack when the change separates into dependent layers. A frontier of two or more ready tickets runs under parallel multi-ticket implementation so the crew chief owns the graph and stack. This file is also the canonical single-ticket worker contract used by parallel ticket workers.

If the owner passes a ticket reference, use the `rata` CLI per `docs/agents/issue-tracker.md` to fetch the ticket from Linear, and refer to it by title in replies so the owner can follow without opening the ticket. If the reference is ambiguous, ask. Use the `rata` CLI for later Linear operations too.

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## 1. Check the gate before the first edit

Read the authorizing record and gate outcomes. Verify every required authorizing gate for the scope is approved before the first edit. Required gates are scope and understanding, the spec, tickets when the work is ticketed, and fog decision gates when the path is foggy.

```text
Is every required authorizing gate for the scope approved (scope/understanding, spec, tickets if ticketed, fog decision gates if foggy)?
├── Pending -> Stop and ask at the gate. Treat a draft or proposal as pending, and make edits only after approval.
└── Yes
    ├── Does the edit stay inside the approved rule changes and file pattern?
    │   ├── Outside -> Stop and reopen the gate. Widen scope only through approval.
    │   └── Yes -> Proceed.
```

Add an unapproved file, skill, script, or test harness only after owner approval. Unasked work looks like progress while bypassing the owner's decision.

## 2. Branch and PR base

Pick the PR shape from the work's dependencies:

```text
Does the work depend on an unmerged branch?
├── Yes
│   ├── One unmerged blocker -> Branch from the blocker's branch and set it as the PR base so the PR shows only this layer's diff.
│   └── Multiple unmerged blockers -> Wait until all but one merge, then stack on the last (a PR targets one base branch).
└── No
    ├── Layered change agreed at the gate (e.g. enabling refactor, then behavior change) -> Open one stacked PR per layer, bottom layer on main and each layer above on the branch beneath it.
    └── Cohesive change, bug fix, or unblocked ticket -> One branch and PR targeting main (or the work item's base commit).
```

Keep every stack base branch until all layers above it merge, because GitHub closes PRs whose base branch is deleted.

## 3. Build and verify

- **Seams and tests:** use test-first development in red-green slices at approved code seams, testing only at the seams approved in the spec, ticket, or gate. For prose or markdown changes, verify against the repo's writing standard. Create a new test harness only with owner approval because an unapproved harness widens the change beyond the approved seams.
- **Domain and design rules:** apply any active API and module boundary design rules, framework guidance, Effect v4 implementation guidance, or behavior-preserving simplification when the change touches module or API interfaces, Effect v4 TypeScript code, or redundant wrappers, duplicate state, or unnecessary indirection.
- **Cleanup when warranted:** after tests pass, apply behavior-preserving simplification when the change introduced redundant wrappers, duplicate state, or unnecessary indirection. For small, already-clean edits, proceed to review.
- **Repo commands:** run the build and check commands the repo documents. If the repo documents none, state that in the PR and create a command only with owner approval because a new command becomes a repo-wide contract.
- **New decision points:** if building reveals a missing decision, stop and walk it with the owner one decision per message so the answer comes from the owner.
- **Review before the PR:** once built, run two-axis code review on each branch against its base branch before opening the PR. Fix the findings, routing structural cleanup findings to a separate behavior-preserving simplification pass. Then push each branch, shape each PR body with gate status, evidence, unlock, and merge danger through PR body shaping, and open its GitHub PR against its base branch. Use `Closes <ticket>` on the PR that finishes the issue and `Refs <ticket>` on lower layers of a layered change. Present a one-screen PR walkthrough in chat.

## 4. Handback

Present each PR in chat as a concise one-screen PR walkthrough (clickable URL, base branch, size bar, Mermaid change map, confidence, and risk). For stacks, present layers bottom-up in merge order. Lead with the verdict in plain words and follow with the walkthrough. Reserve status blocks and bare tracking keys for the PR or tool output. Keep head SHAs in the PR. The owner reviews and merges (bottom-up for stacks).
