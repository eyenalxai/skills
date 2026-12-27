---
name: code-review
description: "Two-axis code review runs Standards and Spec reviews in parallel subagents and reports findings side by side. Use when a diff, branch, or pull request needs review against repository standards and the ticket or spec."
---

# Two-axis review

Review `HEAD` against a fixed point in two parallel subagents so neither axis biases the other:

- **Standards**: conforms to the repo's documented standards, any active API and module boundary design or deep-module design lenses, and the Fowler smell baseline.
- **Spec**: implements the originating issue, ticket, or spec completely and stays inside its scope.

For the originating issue, use the `rata` CLI per the repo's issue-tracker docs.

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## 0. Check the authorizing gate

Read the authorizing record if one exists. State neutrally whether the authorizing gate is approved or pending, using current-state wording from records and artifacts. If pending, label the diff a **proposal**. A review is evidence. Only merge approves the PR gate.

## 1. Pin the fixed point

Use the owner's ref (commit SHA, branch, tag, `main`, or `HEAD~5`). For a stacked PR, use the PR's base branch so only this layer's diff is reviewed. If none was named, ask. Confirm `git rev-parse <fixed-point>` succeeds and `git diff <fixed-point>...HEAD` is non-empty before spawning subagents, then capture `git log <fixed-point>..HEAD --oneline`.

## 2. Locate the spec source (first match wins)

1. Linear issue key in commit messages (for example `Closes <TEAM>-45`), fetched via the `rata` CLI.
2. Path passed as an argument.
3. Matching spec file under `specs/`.
4. Authorizing record (for Change or Bug: problem, constraints, rule changes, file scope).
5. Ticket body and acceptance criteria (for a Feature ticket, with parent spec as context).
6. If none exists, ask the owner. If they confirm a spec is absent, run only the Standards subagent and report `no spec available`.

## 3. Locate standards sources and attach the smell baseline

Find every repo file documenting coding conventions (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, `AGENTS.md`, etc.). When the diff changes module or API interfaces, also apply active API and module boundary design or deep-module design lenses. For a **skill change**, standards sources are `AGENTS.md`, sibling skills for terminology consistency, and any active writing rules. A skill that lists bare rules with unstated reasoning or filler lines that add no behavior-steering value is a Standards finding.

Always paste this **Fowler smell baseline** into the Standards subagent prompt. Documented repo standards override the baseline. Every smell is a labeled judgment call ("possible Feature Envy") rather than a hard breach, and linters and typecheckers own what they already enforce. Smells and fixes:

- **Mysterious Name** (name hides what it does or holds -> rename. When a clear name does not fit, the design is murky).
- **Duplicated Code** (same logic shape repeated across hunks or files -> extract and share).
- **Feature Envy** (method reaches into another object's data more than its own -> move it to that object).
- **Data Clumps** (same fields or params always travel together -> bundle into one type).
- **Primitive Obsession** (raw primitive or string standing in for a domain concept -> give it a small type).
- **Repeated Switches** (same type switch or `if` cascade recurs -> replace with polymorphism or one shared map).
- **Shotgun Surgery** (one logical change scatters edits across many files -> gather cohesive logic into one module).
- **Divergent Change** (one module edits for unrelated reasons -> split by reason to change).
- **Speculative Generality** (abstractions, hooks, or params added for unasked needs -> delete and inline).
- **Message Chains** (deep `a.b().c().d()` caller navigation -> expose one method on the first object).
- **Middle Man** (wrapper that mostly delegates onward -> remove and call the real target).
- **Refused Bequest** (subclass ignores most of what it inherits -> replace inheritance with composition).

## 4. Spawn all review subagents in parallel

Launch both subagents together in one parallel batch and wait for their reports. When reviewing a wave or stack of multiple PRs, launch every PR's Standards and Spec subagent pair together in parallel so the full wave finishes in one round:

- **Standards subagent prompt**: diff command (`git diff <fixed-point>...HEAD`), commit list, standards-source file paths, full smell baseline pasted verbatim, and brief:
  > Report per file/hunk: (a) violations of documented standards (cite file and rule). (b) baseline smells (name smell and `file:line`). Separate hard documented breaches from judgment-call smells. Documented standards override the baseline. Leave linter/typechecker items to those tools. Use neutral language and current state only, under 400 words.
- **Spec subagent prompt**: diff command, commit list, spec path or contents, and brief:
  > Report: (a) missing or partial spec requirements. (b) unasked behavior (scope creep). (c) requirements implemented incorrectly. Cite the spec line and diff `file:line` for each finding. Use neutral language and current state only, under 400 words.

## 5. Aggregate and route fixes

Present `## Standards` and `## Spec` side by side, verbatim or lightly cleaned. Keep axes separate and unranked across axes. A change can pass one and fail the other, and merging hides that. End with a one-line summary: total findings per axis and the worst issue within each axis (pick the worst within each axis and keep axes separate).

Route structural simplification findings (dead wrappers, speculative generality, duplicate state) to the behavior-preserving simplification capability when fixing them. When presenting the reviewed PR to the owner, use the PR walkthrough capability. Done when both axes are reported side by side with cited findings and a per-axis summary.
