---
name: prototype
description: "Run runnable prototyping with a throwaway artifact to answer one concrete design question. Use when a decision needs runnable code or a visible artifact."
---

# Prototype

Build throwaway code that answers one concrete design question fast.

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

**Pick a branch.** Answer "Does this logic or state model feel right?" with `LOGIC.md` (single shareable HTML file with free-play controls and guided walkthroughs), and answer "What does this UI look like?" with `UI.md` (several distinct variations on one route, switchable via URL param and floating bottom bar). If ambiguous and the owner is unavailable, match surrounding code (backend module -> `LOGIC.md`, page or component -> `UI.md`) and state the assumption at the top of the prototype.

## Rules for both branches

1. **Clearly marked throwaway.** Place near the module or page it prototypes, follow existing routing conventions instead of inventing top-level structure, and name it unmistakably as a prototype so it never slips into production.
2. **One command or double-click to run.** Start UI via one existing task-runner command (`pnpm <name>`, `bun <path>`, `python <path>`). Open logic as one standalone HTML file because friction keeps prototypes unrun.
3. **In-memory state only.** If a DB is part of the question, use a scratch DB or file clearly named `PROTOTYPE-wipe-me`.
4. **Skip polish.** Use zero tests, zero abstractions, and only the error handling needed to run.
5. **Render full state.** After every logic action or UI variant switch, display the relevant state directly so the owner can judge without guessing.
6. **Capture the verdict and archive.** Once the question is answered, fold only the validated decision into real code or specs, commit the prototype to a throwaway branch other than `main`, and record a pointer to that branch plus the verdict on the implementation issue.

Done when the question is answered, the validated decision lands in real code or specs, and the prototype is archived with its verdict.
