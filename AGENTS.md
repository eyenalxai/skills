# Skills

A personal skill set for the mission flow.

## Rules

- Skills are markdown. Keep `SKILL.md` concise and process-driven, with reasoning for every non-obvious rule.
- Before writing or editing any skill, load `emil-writing-skills` and `emil-unslop-writing` with the Skill tool. Every line must change what the agent does.
- No em-dashes anywhere in skills, docs, or artifacts.
- Handoff prompts are delivered in chat only. Never put a delivered prompt in an issue, PR, commit, repo file, or mission document. A prompt shape in a skill is a template, not a delivered prompt.
- A decision gate is approved only by the owner's words in the current conversation; the PR gate is approved by merge. Never record an ungiven approval. A handoff prompt reports a gate, never grants it.
- Do not create or update the mission record before the first gate, except for a wayfinder map on the fog path. The mission document is the work item issue itself (bug/change issue, spec, or map), never a separate `Mission:` issue.
- The record is a current-state snapshot updated only at boundaries (gate, handoff, scope change, or error fix). Never post per-decision comments and never record history (prior attempts, sessions, issues, missions, or versions).
- Never reproduce conversation words directly or name who decided in any artifact (issues, comments, PR bodies, commits, specs, tickets, handoffs, reviews). State decisions in neutral, general language. Each artifact-producing skill repeats this rule because skills can load independently.
- Mission flow skills write only `research` markdown and `GLOSSARY.md`; decisions live in the tracker, the PR, or chat. Setup files under `docs/agents/` are repo configuration.
- Gates depend on scope: Change, Bug, and Trivial have only the scope and understanding gate and the PR gate (`not used` for spec/ticket gates, never `skipped`).
- Keep `README.md` in sync whenever a skill is added, renamed, or removed.
- Install with `bunx --bun skills add eyenalxai/skills -g -s '*' -a universal -y`.
- This fork targets the universal agent.

## Scope

This fork is the mission flow, its direct dependencies, and a small set of utilities. Keep it to the skills listed in `README.md`.

## Agent skills

### Issue tracker

Linear, team SKILL, personal workspace, via `rata`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default state labels; `bug` maps to `Bug` and `enhancement` maps to `Improvement`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the root. See `docs/agents/domain.md`.
