# Skills

Personal agent skill for configuring a repo for agent skills.

This fork contains one skill: `setup-agent-skills`. No plugin, no release tooling, no upstream contribution scaffolding.

## Install

Universal agent only:

```sh
bunx --bun skills add eyenalxai/skills -g -s '*' -a universal -y
```

## Entry point

Run `/setup-agent-skills` once per repo. It records the issue tracker and domain docs layout under `docs/agents/`, and adds an `## Agent skills` block to `AGENTS.md`.

## Skills

### Setup

- **setup-agent-skills**: Configure a repo's issue tracker and domain doc layout once per repo.
