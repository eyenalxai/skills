---
name: pr-brief
description: "PR walkthrough. Present a one-screen PR or stack walkthrough with verdict, size bar, change map, confidence, and risk. Use when handing a PR or stack to the owner for review or merge."
---

# PR brief

One PR per brief. The reviewer should know what it does, how big it is, and where it lands in ten seconds, before reading any detail. For a stack, brief each layer separately in bottom-up merge order against its own base branch.

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## Gather (never guess)

```sh
BASE=$(gh pr view <n> --json baseRefName -q .baseRefName)   # or main for a local branch
git fetch origin "$BASE"
B=$(git merge-base "origin/$BASE" HEAD)
git log --oneline "$B..HEAD"        # every commit must belong to this PR
git diff --numstat "$B" HEAD        # bucket by top folder under src/, plus tests, docs/scripts, config
```

Inspect the branch directly because suggested reruns are only claims. Diff against the PR's own base branch because diffing a stacked layer against `main` pulls lower layers into the commit list and inflates the size bar. Before writing the brief, check that the commit list holds only this PR's work. Stray commits, such as unreviewed visible work riding along, commits already in the base branch, or lower-layer commits from an un-rebased stack, are a blocker. Say so on the first line and stop.

## Format

```
### <PR title in plain words> · <branch> -> <base> · <status: ready / in review / needs you>

**PR:** [#12345](https://github.com/<owner>/<repo>/pull/12345) · preview link if there is one
**Stack:** layer <N> of <M> · <merges first | after [#<prev>](<url>)> · unlocks <next layer> *(stacked PRs only)*

**What changes for people:** one sentence.
**Ask:** ship / review the video / pick an option. -> My pick: ...

**Size:** app +58 -35 · tests +316 -95 · docs +27 · 24 files
`app ██░░░░░░░░ tests ████████░░`        (ten blocks split by share of lines)

| Area | Files | Lines | What |
| --- | --- | --- | --- |
| Voice | 3 | +46 -24 | ... |

<mermaid: one `flowchart LR` map, areas as subgraphs, changed files as nodes, arrows for the call path the change adds or fixes. Mark new files ★ and fixed spots in red. 12 nodes max.>

<mermaid: a sequence diagram of before -> after only when behaviour changes over time (sync, gestures, animation). Before and after as two short diagrams, or one diagram with the broken step marked ✗.>

**Confidence:** high / medium / low, one line on the concrete reason (review depth, live check, or what gives confidence) rather than generic "tests pass" boilerplate.

**Risk:** blast radius in one line, plus what isn't verified.
```

## Rules

- Always link the PR as a full clickable URL on the line under the heading, plus a preview link if one exists.
- Show the base branch in the heading. For a stack, brief each layer separately in bottom-up merge order so each review stays scoped to one diff.
- Put plain words first. Use file names only in the table and the diagram.
- Show the size bar as real code vs tests vs docs, and focus on how much of it is app code.
- Put **Confidence** and **Risk** on their own separate lines so both stand out immediately.
- Require concrete evidence for any proof line: include a real video, preview link, or measured benchmark when one exists because a generic `**Proof:** ran tests` claim carries no evidence.
- Keep the Mermaid small enough to read on a phone: 12 nodes max, short labels.
- Include only what helps the reviewer decide.
