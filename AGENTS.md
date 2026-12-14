# Skills

A personal skill set containing `setup-agent-skills`.

## Rules

- Skills are markdown. Keep `SKILL.md` concise and process-driven, with reasoning for every non-obvious rule.
- Before writing or editing any skill, load `emil-writing-skills` and `emil-unslop-writing` with the Skill tool. Every line must change what the agent does.
- No em-dashes anywhere in skills, docs, or artifacts.
- Never reproduce conversation words directly or name who decided in any artifact (issues, comments, PR bodies, commits, specs, tickets, ADRs, reviews). State decisions in neutral, general language.
- Keep `README.md` in sync whenever a skill is added, renamed, or removed.
- Install with `bunx --bun skills add eyenalxai/skills -g -s '*' -a universal -y`.
- This fork targets the universal agent.

## Scope

This fork contains only `setup-agent-skills`. Keep it to the skills listed in `README.md`.

## Agent skills

### Issue tracker

Linear, team SKILL, personal workspace, via `rata`. See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the root. See `docs/agents/domain.md`.
