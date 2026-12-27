---
name: research
description: Investigate a question against pinned source code and primary docs using wide parallel subagents, and capture cited findings marked not source of truth.
---

# Research

Investigate a question against primary sources and capture cited findings. Every findings file written by this skill is exploratory and carries the warning banner below.

## Parallel execution

Delegate every multi-file, large-file (over ~300 lines), directory, sibling or dependency repo, research doc, or multi-skill read ("read every X skill") to parallel read-only subagents in one batch. Keep main-session reads limited to one small known file or symbol, or exact line-range spot-checks of worker findings. Why: raw source volume in the main session evicts decision state, while parallel subagents keep main context light.

- **Stage 1, parallel fan-out:** Slice the unknowns into disjoint lenses (codebase reality, pinned dependency source, primary specs and docs, prior art, edge cases, failure modes, integration constraints) and launch all tracks together in one batch (5 to 15+ workers for broad investigations). Use Code Mode `agent()`/`llm()` inside `execute` when available; otherwise launch parallel read-only `subagent` calls in one turn.
- **Disk-backed worker dumps:** Each worker writes its raw notes to a scratch file (`/tmp/opencode/` or OS temp) with the warning banner at the top and returns a dense, bounded, cited summary (`file:line`, commit or version, contradictions, gaps).
- **Stage 2, lossless synthesis:** Pass every complete raw worker report through one strong synthesis pass. In Code Mode, pass the disk reports to one strong pass; with direct `subagent` calls, synthesize in a subagent reading the scratch files (or synthesize the bounded summaries and spot-check exact line ranges) so raw dumps stay out of main context. Resolve contradictions and verify high-impact claims against primary sources.

## Code before web (for software questions)

Run every step below inside parallel subagents; keep main-session reads to exact line-range spot-checks.

1. **Check disk first.** Read the manifest and lockfile for the exact pinned version. Inspect repo code, examples, installed dependency source, vendored copies, or a path the owner named. Pinned source is what actually runs.
2. **Fetch upstream if disk source is missing or minified.** Clone or fetch the upstream repo at the pinned tag or commit.
3. **Trace the actual execution path.** Start at the entry point and read the implementation, types, tests (which capture edge cases prose omits), and changelog (which dates behavior changes).
4. **Cite file, line, and version/commit** for every claim so a later session can open the exact proof.

For non-code questions (pricing, hosted API terms, quotas), use official first-party docs and state that the answer rests on prose. Use secondary write-ups strictly as leads to locate primary sources.

## Findings files

Write a findings file when the findings need to persist across steps or sessions (for example, raw swarm worker dumps on disk or a saved research note under `docs/research/<slug>.md` or scratch). Answer directly in chat when persistence is unnecessary.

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
- [ ] Strong-pass verification ran on all worker outputs; conflicts and missing facts are surfaced.
- [ ] Multi-file, large-file, external-repo, and multi-skill reads ran in parallel subagents with raw dumps on disk.
