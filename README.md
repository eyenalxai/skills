# Skills

Personal agent skills for one guided flow from a request through research, grilling, specs, tickets, implementation, and review to reviewable pull requests. Includes the workflow skills it builds on, vendored here.

This fork keeps the mission flow, its direct dependencies, the workflow skills, and a small set of utilities. It ships as plain skill files under `skills/<name>/`.

## Install

Universal agent only:

```sh
bunx --bun skills add eyenalxai/skills -g -s '*' -a universal -y
```

## Conventions

- **Self-contained and composable skills.** Each skill describes its own capabilities, inputs, outputs, and boundaries in plain terms, and the agent loads matching skills from the available skills list.
- **Narrower specialist wins.** When multiple loaded skills overlap, the narrower specialist skill takes priority.
- Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.
- **Global pushback trigger.** When the owner challenges a finding, recommendation, or fact, check it with a falsifiable test before replying. Stop on failure and leave preferences to the owner.
- **Affirmative rules and clean punctuation.** Phrase every rule as a required action, and use periods or commas for punctuation.

## Entry point

Run `/setup-agent-skills` once per repo before the first mission. It records Linear issue tracking conventions and triage labels under `docs/agents/`, and adds an `## Agent skills` block to `AGENTS.md`.

```text
/mission <request>
```

A mission:

- classifies scope with a decision tree (Bug, Fog, Feature, Change, Trivial).
- grounds facts with parallel research before asking questions.
- runs the grill one decision per message.
- gates scope, spec, fog decisions, tickets, and PRs on your approval.
- runs ready frontiers up to a cap of 20 tickets, stacking dependent tickets by blocking edge.
- builds a 1-ticket frontier or a multi-ticket frontier with one subagent worker per ticket where checkouts can be isolated, handing off only when work travels or context fills up.
- keeps one work item record and reference index updated only at boundaries, in neutral current-state language reflecting only the present.
- ends at one PR per ticket or layer (stacked when work builds on unmerged layers), shaped and merged bottom-up for stacks.

Commands: `/mission continue`, `/mission status`, `/mission handoff`, `/mission done`.

Handoff prompts are delivered in chat only and kept separate from durable records.

## Skills

### Setup

- **setup-agent-skills**: Configure a repo for Linear issue tracking, GitHub pull requests, and the triage label vocabulary before first use of the workflows.

### Mission

- **mission**: Run one guided mission from request through scope classification, evidence gathering, questioning, gates, implementation, and review to reviewable pull requests.
- **full-send**: Owner-invoked standing authorization for an active mission that approves each gate after its checklist passes, picks recommended options, reviews open pull requests, and merges bottom-up.
- **router**: Find the matching workflow capability and next step.

### Flow

- **grilling**: Run requirements grilling and one-decision-per-message questioning.
- **wayfinder**: Run fog mapping to chart an uncertain multi-session effort as one map issue with child decision tickets.
- **research**: Run evidence gathering with pinned citations and parallel read-only research subagents.
- **prototype**: Run runnable prototyping with a throwaway artifact to answer one concrete design question.
- **to-spec**: Run spec drafting to synthesize settled decisions into a concise spec and publish it after the gate.
- **to-tickets**: Run ticket graph cutting to split an approved spec into vertical tracer-bullet tickets with blocking edges.
- **implement**: Run single-ticket implementation through test-first development, two-axis review, and PR handback.
- **implement-spec**: Run parallel multi-ticket implementation as crew chief for a ready frontier with isolated workers, stacked PRs, and bottom-up handback.
- **tdd**: Run test-first development in vertical red-green slices at approved seams.
- **code-review**: Run two-axis code review on Standards and Spec in parallel subagents and report findings side by side.
- **pr**: Shape a pull request body with gate status, visual summary, evidence, unlock, and merge danger.
- **diagnosing-bugs**: Run reproduction diagnosis with a tight red-capable loop, minimization, ranked hypotheses, and a gated regression fix.
- **triage**: Run issue triage to verify incoming issues and external PRs and write agent-ready briefs.
- **codebase-design**: Run deep-module design with shared vocabulary and parallel interface comparisons.

### Workflow

- **swarm**: Run a parallel investigation swarm across disjoint lenses with one lossless synthesis pass and cited findings.
- **decisions**: Walk open decisions one per message in plain Markdown with a recommended pick.
- **catch-up**: Write a short plain-English status summary grouped by theme.
- **api-design**: Run API and module boundary design with six lenses.
- **simplify**: Run behavior-preserving simplification to delete unnecessary concepts, state, and indirection.
- **first-principles**: Run limit verification from first principles when a claimed tool, API, or library limit blocks a branch.
- **pr-brief**: Present a one-screen PR or stack walkthrough with verdict, size bar, change map, confidence, and risk.
- **effect**: Apply production Effect v4 TypeScript guidance.

### Handoff

- **handoff**: Write a session handoff document and self-contained next-session prompt.

### Utilities

- **pushback**: Verify a challenged finding, recommendation, or fact with a falsifiable test before replying.
- **improve-codebase-architecture**: Run an architecture survey that audits shallow modules, implicit state machines, unenforced invariants, and out-of-policy tests.
- **to-questionnaire**: Turn a decision the owner cannot answer alone into a discovery questionnaire for one recipient.
- **wait-what**: Stop and re-pitch the last message in plain English when a reply does not land.
