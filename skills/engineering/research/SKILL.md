---
name: research
description: Investigate a question against pinned source code and primary docs using Kit's swarm pipeline, and capture cited findings marked not source of truth.
---

# Research

Investigate a question against primary sources and capture cited findings. Every findings file written by this skill is exploratory and must carry a visible "do not use as source of truth" warning.

## Execution with `swarm`

Load `swarm` with the Skill tool when the question has multiple disjoint angles, spans many files, or compares options:

- Run Stage 1 parallel workers across non-overlapping lenses (codebase reality, pinned dependency source, primary specs/docs, prior art, edge cases).
- Always run Stage 2 (one lossless strong synthesis pass). Never pre-filter worker reports and never report unverified fast-worker numbers, quotes, or claims directly to the owner.
- If the harness lacks Code Mode `agent()`/`llm()`, fall back to parallel read-only subagents and run one verification pass over all raw outputs yourself.
- For a single narrow lookup, read the primary source directly instead of spinning up a swarm.
- If the question is whether a claimed tool, API, or library limitation is real, load `first-principles`.

## Code before web (for software questions)

1. **Check disk first.** Read the manifest and lockfile for the exact pinned version. Inspect repo code, examples, installed dependency source, vendored copies, or a path the owner named. Docs sites describe latest; pinned source is what actually runs.
2. **Fetch upstream if disk source is missing or minified.** Clone or fetch the upstream repo at the pinned tag or commit.
3. **Trace the actual execution path.** Start at the entry point and read the implementation, types, tests (which capture edge cases prose omits), and changelog (which dates behavior changes).
4. **Cite file, line, and version/commit** for every claim so a later session can open the exact proof.

For non-code questions (pricing, hosted API terms, quotas), use official first-party docs and state that the answer rests on prose rather than code. Treat secondary write-ups as leads to find primary sources, never as proof.

## Findings files (never source of truth)

Only write a findings file when the findings need to persist across steps or sessions (for example, raw swarm worker dumps on disk or a saved research note under `docs/research/<slug>.md` or scratch). Prefer answering in chat when persistence is not needed.

Every findings file (worker dump, synthesis, or saved research file) **must** begin right below the title with this warning:

```markdown
> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.
```

Rules for every findings file:

- **Neutral current state only.** Never quote conversation words, name who decided, or log prior attempts or sessions.
- **One claim, one citation.** Exact URL or file path, plus section or line, plus version or commit. Whole-site links are rejected.
- **Name conflicts explicitly.** When two primary sources disagree, report both, name the conflict, and state which one the repo follows and why. Never pick silently.
- **Name missing facts explicitly.** When sources do not answer the question, state what was checked and leave it unanswered. Never invent a plausible fill-in.
- **Label secondary-only evidence.** If no primary source exists, mark the claim `secondary` and note what it cites.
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
- [ ] Strong-pass verification ran on all fast-worker outputs; conflicts and missing facts are surfaced.

When the owner challenges a finding, a recommendation, or a fact, load `pushback` before you reply.
