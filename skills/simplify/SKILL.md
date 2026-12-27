---
name: simplify
description: "Behavior-preserving simplification. Delete unnecessary concepts, state, and indirection without changing behavior. Use when code or docs carry redundant wrappers, duplicate state, or unnecessary indirection."
---

# Simplify

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

Reduce concepts, state, indirection, and work as well as line count. Preserve real capabilities, public interfaces, error behavior, and lifecycle guarantees. Treat feature removal as a human product call outside cleanup.

## Tactics

On big scopes (PRs, subsystems, whole-codebase passes), run wide parallel fan-out across disjoint lenses: dead code and single-use wrappers, derivable or duplicate state and flags, reimplementation of existing repo or framework primitives, leaky APIs and parameter sprawl, hot-path wasted work, and the inversion lens "how do we delete 40 to 50% of this while keeping identical behavior?", judged by one lossless skeptic pass against real callers and tests. On every pass, route fresh reads of current files, callers, and the last diff through the same parallel batch so fixes that exposed new redundancy get caught. Keep changes behavior-preserving and local, and prefer zero edits over cosmetic rewrites or moving complexity into a neighboring file. Run affected tests and typechecks after each batch and report anything unverified.
