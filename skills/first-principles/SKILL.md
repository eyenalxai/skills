---
name: first-principles
description: "Limit verification. Test a claimed tool, API, or library limit from first principles and return an evidence-backed seam or spike plan. Use when a workaround rests on an unproven limit."
---

# First principles

A "can't" is a hypothesis to test. Find the layer where the limitation actually lives, then decide from evidence whether to work within it, go under it, or rebuild that layer.

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

Reference case (Hex, Oct 2026): "Parakeet has no custom vocabulary" looked final. Reading NVIDIA's phrase-boosting paper and transcribe.cpp's decoder showed greedy decode ends in a plain argmax on the host, so a gated logit boost for user terms took a few hundred lines with no retraining.

## 1. State the limitation precisely

Write one line stating what we want, what blocks it, and who says it is blocked (docs, an error, an agent's assumption, folklore). Done when the blocker is a specific claim someone could check.

## 2. Research both ends of the timeline

Run wide parallel fan-out with 5 to 16 fast read-only subagents split across three angles: **primary sources** (actual source code, recent and decades-old papers, specs, release notes), **prior art** (how competitors and other projects solved it and what users ask for in issues), and **the mechanism** (trace the data path to the exact line enforcing the limit). Done when you can point to the file:line, paper section, or spec clause where the limit lives, or show that it does not exist.

## 3. Find the seam

Ask in order: (1) Is the limit real, or only in the wrapper or API surface we use? (2) Is there a lower layer we control (decoder loop, raw buffers, protocol, build step) where the goal becomes easy? (3) Would a small purpose-built implementation beat the general one? Name what ours would do differently and the size of a first version. Rewrites are cheap, so from-scratch is a real option. Done when you have 2 or 3 candidate approaches, including at least one that goes under or replaces the blocking layer.

## 4. Plan from evidence

Hand the findings to one strong planning agent to synthesize a phased plan with a **measurable gate**: an eval, benchmark, or test that decides go/no-go (use a measure-change-measure loop). Start with a short spike that proves or kills the riskiest assumption. Done when the plan names the gate, the spike, and the evidence behind the recommendation.

## 5. Recommend

Tell the user the limitation, where it really lives, the recommended approach and why evidence supports it, and the gate. Build the spike when the change is in your lane. Bring anything outward or costly to the user first. Done when the recommendation names the real layer, the chosen approach, and the gate.
