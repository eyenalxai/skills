# Skills

A personal skill set for the mission flow, built around an orchestrator/worker split:

- **Orchestrator (forest):** `opencode-go/kimi-k3.1-pro` runs the main session, holds architectural judgment and gates, critiques worker outputs, and writes everything the owner reads.
- **Workers (trees):** `openrouter/deepseek/deepseek-v4.1-flash-1017#max` runs inside `explore` and `general` subagents for codebase scanning, research, debugging loops, prototyping, implementation, and diff reviews.

## Rules

- Skills are markdown. Keep `SKILL.md` concise and process-driven, with reasoning for every non-obvious rule.
- Before writing or editing any skill, load `emil-writing-skills` and `emil-unslop-writing` with the Skill tool. Every rule changes what the agent does, and every skill is written by the orchestrator (`opencode-go/kimi-k3.1-pro`), never left in raw worker prose.
- No em-dashes anywhere in skills, docs, or artifacts.
- Keep the orchestrator's context lean. Workers return compact structured reports with pointers, never raw dumps of files or logs. When worker output is off-track, send targeted redirection to the same worker `sessionID` rather than restarting or doing the tree work in the main session.
- Handoff prompts are delivered in chat only. Never put a delivered prompt in an issue, PR, commit, repo file, or mission document. A prompt shape in a skill is a template, not a delivered prompt.
- A decision gate is approved only by the owner's words in the current conversation; the PR gate is approved by merge. Never record an ungiven approval. A handoff prompt reports a gate, never grants it.
- Do not create or update the mission record before the first gate, except for a wayfinder map on the fog path. The mission document is the work item issue itself (bug/change issue, spec, or map), never a separate `Mission:` issue.
- The record is a current-state snapshot updated only at boundaries (gate, handoff, scope change, or error fix). Never post per-decision comments and never record history (prior attempts, sessions, issues, missions, or versions).
- Never reproduce conversation words directly or name who decided in any artifact (issues, comments, PR bodies, commits, specs, tickets, ADRs, handoffs, reviews). State decisions in neutral, general language. Each artifact-producing skill repeats this rule because skills can load independently.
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
