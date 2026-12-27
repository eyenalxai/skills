---
name: implement-spec
description: "Parallel multi-ticket implementation. Act as crew chief for a ready frontier with isolated workers, stacked PRs, review before PR, and bottom-up handback. Use when two or more ready tickets need parallel implementation."
---

# Implement spec

Run a frontier of two or more ready tickets as **crew chief**. Claim ready tickets, spawn one isolated worker subagent per ticket, review each branch against its base before opening its PR, and report the stack bottom-up for the owner to merge. A one-ticket frontier uses single-ticket implementation directly.

The coordinating session acts as crew chief. Use the `rata` CLI per `docs/agents/issue-tracker.md` for every Linear operation. Stay in one session across phase changes because workers already isolate ticket contexts. If the harness cannot isolate checkouts, run tickets sequentially in one checkout and say so because parallel edits in one directory conflict.

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## Gate check

Read the authorizing record first. Both the **scope and spec gate** and the **tickets gate** must be approved (plus **decision gates** on a fog path). If any gate is pending, stop and ask. Building a graph on an unapproved decision multiplies the mistake across every ticket.

## Steps

1. **Load the graph.** Read the spec, tickets, work record, and frontier cap (20 tickets unless the work record overrides it). Each ticket delivers one PR, branched from `main` when independent or stacked on its blocker's branch when dependent.
2. **Optional shared exploration.** If several tickets touch unfamiliar areas, launch parallel exploration subagents to write shared notes outside the repo (e.g., OS temp dir). One shared pass is faster than repeating the same search in every worker.
3. **Claim the frontier.** Assign every ready ticket to yourself in Linear before spawning workers so another session stays off them. Release the claim if a worker fails before reporting a branch for review.
4. **Prepare branch bases** using the stacked-branch rule:
   - Zero blockers: branch from `main` (or the work item's named base commit).
   - One unmerged blocker: branch from the blocker's branch once that branch exposes the needed interface so dependent layers run in parallel.
   - Multiple blockers: wait until all but one merge, then branch from the last.
5. **Launch the full frontier in parallel** in batches of 5 to 16 workers within the 20-ticket frontier cap, one isolated worker subagent per ready ticket in its own worktree or checkout. Launch the whole ready batch together in one turn so independent tickets progress concurrently. Give sparse pointers only (its ticket, the relevant spec section, shared notes, base branch). Each worker follows the single-ticket implementation contract:
   - confirm its checkout is based on its target base branch.
   - use test-first development in red-green slices at approved code seams, applying any active API and module boundary design rules, framework guidance, Effect v4 implementation guidance, or behavior-preserving simplification where relevant.
   - commit to its layer, rebase onto its base branch, push the branch, and report the branch name. Report any blocker instead of pushing.
6. **Review every wave branch before opening PRs.** Run parallel two-axis code review on each wave branch against its base branch with the ticket as spec source. Launch Standards and Spec review subagents concurrently across every branch in the wave, using fresh review subagents independent from the build workers. Fix findings, using a separate behavior-preserving simplification pass for structural cleanup. Shape each PR body with gate status, evidence, unlock, and merge danger through PR body shaping, then open one GitHub PR per branch against that base branch with `Closes <ticket>`.
7. **Clean up worktrees.** Remove worker worktrees once branches are pushed and PRs are open, but **keep all branches** until merged because deleting a base branch closes stacked PRs above it.
8. **Report bottom-up and stop.** Present each PR in merge order as a concise one-screen PR walkthrough (clickable URL, base branch, size bar, change map, confidence, risk). Name the next frontier in plain words (keep head SHAs in the PR). Wait for the owner to merge bottom-up.

## After a merge

When a stack's bottom PR merges, retarget the next layer's PR to `main`, fetch `origin`, and rebase that branch onto `origin/main`. Then rebase each layer above onto the updated branch beneath it so every open PR shows only its own diff. If the merge unblocks new tickets, start them up to the cap (stay in this session if context holds, otherwise hand off). If asked to merge, use a merge commit.

Once every ticket is merged, close the parent spec issue with a neutral comment linking the merged PRs. Ticket PRs close tickets while the parent spec stays open until this closure.
