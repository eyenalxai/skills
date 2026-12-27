---
name: research
description: "Run evidence gathering with pinned citations and parallel read-only research subagents. Use when a question spans multiple files, dependencies, docs, or external repositories, or the user asks for research."
---

# Research

Investigate a question against primary sources and capture cited findings. Every findings file written here is exploratory and carries the visible source-of-truth warning banner below.

## Protect main context

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## Parallel fan-out and synthesis pipeline

Run one wide parallel fan-out whenever a question spans multiple files, dependencies, options, or domains. Slice Stage 1 into disjoint lenses and launch all tracks together in one parallel batch, using 5 to 16 workers for broad or greenfield investigations and scaling with the number of independent unknowns.

- **Stage 0, optional pre-scout (walking in cold).** When the real tracks are unclear, launch 5 to 16 quick read-only workers in parallel to map the terrain, then emit the concrete list of disjoint tracks for Stage 1.
- **Stage 1, wide parallel fan-out.** Fan out across every real unknown in one parallel batch so all angles finish in one wall-clock round. Assign each worker one crisp, non-overlapping lens: codebase reality, pinned dependency source, primary specs and docs, prior art, edge cases, failure modes, API and integration constraints, or UX constraints. Use Code Mode `agent()`/`llm()` inside `execute` when available. Otherwise launch the full parallel batch of read-only `subagent` calls in one turn. In Code Mode, batch up to 16 concurrent `agent()` calls and 32 concurrent `llm()` calls per script with `Promise.allSettled` so one failure leaves the rest intact.
- **Stage 2, lossless synthesis (always run).** Pass every complete raw worker report through one strong synthesis pass. In Code Mode, pass the raw disk reports directly to one strong synthesis pass. With direct `subagent` calls, run Stage 2 in a synthesis subagent that reads the scratch files, or synthesize the bounded worker summaries and spot-check exact line ranges. Keep raw dumps on disk and out of the main context in both modes. The main context receives only bounded summaries and spot-checks. Resolve contradictions, verify high-impact claims against primary sources, and emit the synthesis plus any open hypotheses or spikes.
- **Stage 3, optional verification.** When synthesis surfaces load-bearing guesses or risky claims, launch another parallel batch of read-only verification workers to test them. Feed results back to the strong pass once if they contradict the synthesis, then stop once evidence settles the question.

## Worker output contract

- Write every raw worker output to a report file under `/tmp/opencode/` with the warning banner right below the title.
- Each worker returns a dense, bounded, cited summary with `file:line`, commit or version, contradictions, and gaps. Keep the full raw dump in the report file.
- Start every raw report, synthesis, or artifact written to disk right below the title with the warning banner below.

```markdown
> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.
```

## Code before web (for software questions)

Run every step in this section inside parallel subagents, and keep inline main-session work limited to exact line-range spot-checks.

1. **Check disk first.** Read the manifest and lockfile for the exact pinned version. Inspect repo code, examples, installed dependency source, vendored copies, or a path the owner named. Pinned source is what actually runs.
2. **Fetch upstream if disk source is missing or minified.** Clone or fetch the upstream repo at the pinned tag or commit.
3. **Trace the actual execution path.** Start at the entry point and read the implementation, types, tests (which capture edge cases prose omits), and changelog (which dates behavior changes).
4. **Cite file, line, and version or commit** for every claim so a later session can open the exact proof.

For non-code questions (pricing, hosted API terms, quotas), use official first-party docs and state that the answer rests on prose. Use secondary write-ups strictly as leads to locate primary sources.

## Findings files

Write a findings file when the findings need to persist across steps or sessions (for example, raw worker dumps on disk or a saved research note under `docs/research/<slug>.md` or scratch). Answer directly in chat when persistence is unnecessary.

Start every findings file (worker dump, synthesis, or saved research file) right below the title with this warning:

```markdown
> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.
```

Rules for every findings file:

- **Neutral current state.** State verified facts in neutral, general language reflecting current state only.
- **One claim, one citation.** Give the exact URL or file path, plus section or line, plus version or commit.
- **Name conflicts explicitly.** When two primary sources disagree, report both, name the conflict, and state which one the repo follows and why.
- **Name missing facts explicitly.** When sources leave a question unanswered, state what was checked and leave the gap open.
- **Label secondary-only evidence.** When only secondary evidence exists, mark the claim `secondary` and note what it cites.
- **Redact secrets.** Strip credentials, tokens, and PII before writing.

## Output shape

```markdown
# <question>

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

Date: <YYYY-MM-DD>
Status: answered | partial | conflict

## Answer

<Shortest direct answer, with confidence and scope.>

## Evidence

- <claim>: <path or URL>, <section or line>, <version or commit>

## Conflicts

- <source A> says <X>; <source B> says <Y>. Repo follows <X> because <reason>. (Omit if none.)

## Not found

- <gap>: checked <sources>; no answer. (Omit if none.)

## References

- <source>: <path or URL>, <why it matters>
```

## Check before delivering

- [ ] Every findings file carries the "Do not use as source of truth" warning at the top.
- [ ] Every claim carries a file/line or URL/section citation plus date and version.
- [ ] Pinned source code was read for code claims, or its absence is stated.
- [ ] Stage 2 lossless synthesis ran on all raw worker outputs, with conflicts and missing facts surfaced.
- [ ] Raw worker dumps live in scratch files with the warning banner, and workers returned dense, bounded, cited summaries.
- [ ] Multi-file, large-file, sibling-repo, and multi-skill reading ran in parallel subagents, and main-session work stayed to bounded summaries and spot-checks.
- [ ] Main context contains only bounded summaries and spot-checks, while raw worker dumps stay on disk.
