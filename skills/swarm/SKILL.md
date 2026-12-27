---
name: swarm
description: "Run a parallel investigation swarm across disjoint lenses with one lossless synthesis pass and cited findings. Use when a question needs wide parallel breadth or multiple independent research tracks."
---

# Swarm

Spend cheap parallel compute for wide breadth across **disjoint** angles, then run one strong lossless pass for truth. Use Code Mode `execute` with `agent()` and `llm()` when available. When the harness exposes the `subagent` tool directly instead, launch the same wide parallel fan-out with `subagent` calls in a single turn. In both modes, keep raw worker dumps on disk and out of the main context.

## Protect main context

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## Worker output contract

- Each worker writes its full raw report to `/tmp/opencode/` when it is produced.
- Each worker returns a dense, bounded, cited summary with concrete numbers, `file:line` or URLs, commit or version, contradictions, and gaps. The raw report stays in the scratch file.
- Start every raw report, synthesis, or artifact written to disk right below the title with the warning banner below.

```markdown
> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.
```

## Pipeline (Stage 0 and Stage 3 are optional, and Stage 2 always runs)

1. **Stage 0, optional pre-scout (walking in cold).** When the real tracks are unclear, launch 5 to 16 quick read-only workers in parallel to map the terrain, then emit the concrete list of disjoint tracks for Stage 1.
2. **Stage 1, wide parallel deep swarm (5 to 16 workers).** Fan out aggressively across every real unknown in one parallel batch so all angles finish in a single wall-clock round. Assign each worker one crisp, non-overlapping lens: codebase reality, pinned dependency source, primary specs and docs, prior art and postmortems, correctness and edge cases, API and module boundaries, deletion / half-reduction, adversarial / negative search, live data and economics, physical floor, hot-path perf and UX, plus 1 to 2 wildcards. Each worker writes its raw report to disk and returns only its bounded cited summary.
3. **Stage 2, one lossless strong pass.** Keep raw worker dumps on disk and out of the main context in both Code Mode and direct `subagent` mode. In Code Mode, pass every complete raw worker report from disk straight into **one strong model** pass. With direct `subagent` calls, run Stage 2 in a dedicated synthesis subagent that reads the scratch files, or synthesize the bounded worker summaries and spot-check exact line ranges for high-impact claims. Main context carries only bounded summaries and targeted spot-checks. Resolve contradictions, verify high-impact fast-worker claims against real files and numbers, and emit the synthesis plus any open hypotheses or spikes to test.
4. **Stage 3, optional verification, spike, or profile swarm.** When Stage 2 surfaces load-bearing guesses, risky fixes, or performance claims, launch another parallel batch of workers to run focused spikes, throwaway experiments, benchmarks, or profiles against the real system. Feed measurements back to the strong pass once if they contradict the synthesis, then stop once evidence settles the question.

## Rules

- **Maximize parallel breadth.** Launch every disjoint track together in one batch (`Promise.allSettled` in Code Mode, or parallel `subagent` tool calls in one message) so independent investigations run concurrently.
- **Keep worker outputs dense.** Put concrete numbers, `file:line` or URLs, and contradictions at the top of each returned summary. Keep bulky dumps on disk.
- **Respect runtime limits.** In Code Mode, batch up to 16 concurrent `agent()` calls (100 total) and 32 concurrent `llm()` calls (500 total) per script using `Promise.allSettled` so one failure leaves the rest intact. With top-level `subagent` calls, launch all independent tracks in parallel in one turn within the 5 to 16 worker range.
- **Keep the strong pass lossless.** Pass full worker outputs into Stage 2 from disk or via a synthesis subagent so the synthesis sees every detail and catches contradictions across workers while raw dumps stay out of the main context.
- **Verify fast-worker claims before reporting.** Gate every fast-worker number, quote, or comparison through Stage 2 or direct source inspection before delivering it to the owner.
- **Mark findings exploratory.** Start every raw report, synthesis, or artifact written to disk right below the title with the warning banner above.
