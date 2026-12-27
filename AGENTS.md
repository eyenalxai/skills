# Skills

A personal skill set for the mission flow, including the workflow skills it builds on (which take priority wherever they overlap).

## Rules

- Skills are markdown. Keep `SKILL.md` concise and process-driven, with reasoning for every non-obvious rule.
- Before writing or editing any skill, load `emil-writing-skills` and `emil-unslop-writing` with the Skill tool. Every line must change what the agent does.
- No em-dashes anywhere in skills, docs, or artifacts.
- Never write ADRs, project docs, or glossary files during skill runs. Findings files written by `research` or `swarm` must carry the "Do not use as source of truth" warning at the top.
- Skills are self-contained and compose without naming each other. When loaded skills overlap, the narrower skill takes priority.
- Delegate multi-file, large-file (over ~300 lines), external-repo, and multi-skill reads to parallel read-only subagents that write raw notes to scratch files and return bounded cited summaries. Keep main-session reads limited to orientation files, one small known file or symbol, or exact line-range spot-checks.
- Handoff prompts are delivered in chat only. Never put a delivered prompt in an issue, PR, commit, repo file, or mission document. A prompt shape in a skill is a template, not a delivered prompt.
- A decision gate is approved only by the owner's words in the current conversation; the PR gate is approved by merge. Never record an ungiven approval. A handoff prompt reports a gate, never grants it.
- Do not create or update the mission record before the first gate, except for a wayfinder map on the fog path. The mission document is the work item issue itself (bug/change issue, spec, or map), never a separate `Mission:` issue.
- The record is a current-state snapshot updated only at boundaries (gate, handoff, scope change, or error fix). Never post per-decision comments and never record history (prior attempts, sessions, issues, missions, or versions).
- Never reproduce conversation words directly or name who decided in any artifact (issues, comments, PR bodies, commits, specs, tickets, handoffs, reviews). State decisions in neutral, general language. Each artifact-producing skill repeats this rule because skills can load independently.
- Gates depend on scope: Change, Bug, and Trivial have only the scope and understanding gate and the PR gate (`not used` for spec/ticket gates, never `skipped`).
- Keep `README.md` in sync whenever a skill is added, renamed, or removed.
- Use stacked PRs when work spans dependent tickets or layers (such as an enabling refactor before a behavior change), with each PR targeting the branch it builds on and layers merged bottom-up. Keep cohesive single-layer edits as one PR.
- Install with `bunx --bun skills add eyenalxai/skills -g -s '*' -a universal -y`.
- This fork targets the universal agent.

## Scope

This fork keeps the mission-flow skills, utilities, and workflow skills listed in `README.md`, all flat under `skills/<name>/`.

## Agent skills

### Issue tracker

Linear for issues and specs; GitHub for pull requests. Load the `rata` skill for Linear operations. See `docs/agents/issue-tracker.md`.

### Triage labels

Triage roles map to `Bug`, `Improvement`, `Feature`, `Needs Triage`, `Needs Info`, `Ready For Agent`, `Ready For Human`, `Cancelled`, and `Duplicated`, with color families recorded for each label. Wayfinder labels use a violet-to-pink family. See `docs/agents/triage-labels.md`.
