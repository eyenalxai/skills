# Skills

Personal agent skills for one guided flow: from a request through grilling, docs, research, specs, tickets, implementation, and review to reviewable pull requests.

This fork keeps the mission flow, its direct dependencies, and a small set of utilities. No plugin, no release tooling, no upstream contribution scaffolding.

## Install

Universal agent only:

```sh
bunx --bun skills add eyenalxai/skills -g -s '*' -a universal -y
```

## Entry point

Run `/setup-agent-skills` once per repo before the first mission. It records the issue tracker, triage labels, and domain docs under `docs/agents/`, and adds an `## Agent skills` block to `AGENTS.md`.

```text
/mission <request>
```

A mission:

- classifies scope with a decision tree (Bug, Fog, Feature, Change, Trivial);
- runs the grill with `grilling` and `domain-modeling`;
- gates scope, spec, fog decisions, tickets, and PRs on your approval;
- runs ready frontiers up to a cap of 10 tickets, stacking dependent tickets by blocking edge;
- builds a 1-ticket frontier with `implement` and a multi-ticket frontier with `implement-spec` (one subagent worker per ticket where checkouts can be isolated), handing off only when work travels or context fills up;
- keeps one work item record and reference index updated only at boundaries, in neutral current-state language with no history;
- ends at one PR per ticket, reported and merged bottom-up for stacks.

Commands: `/mission continue`, `/mission status`, `/mission handoff`, `/mission done`.

Handoff prompts are delivered in chat only and never pasted into durable records.

## Skills

### Setup

- **setup-agent-skills**: Configure a repo's issue tracker, triage labels, and domain doc layout once before the first mission.

### Mission

- **mission**: Drive work from request to reviewable PRs with scope classification, grilling, gates, frontier planning, references, and handoffs.
- **router**: Pick the right skill or check live tracker/PR state and return the single next step.

### Flow

- **grilling**: Interview primitive. Builds the fact base and works the design tree in full-frontier rounds until shared understanding is confirmed.
- **grill-me**: Stateless grill for a plan or design with no repo.
- **grill-with-docs**: Standalone grill inside a repo that updates `GLOSSARY.md` and ADRs inline.
- **domain-modeling**: Sharpen project terminology and write `GLOSSARY.md` and ADRs when warranted.
- **wayfinder**: Chart foggy work as one map issue with child decision tickets, resolving them until the path to the destination is clear.
- **research**: Investigate questions against pinned source code and official docs in background agents, or fan out independent questions in parallel.
- **prototype**: Build throwaway logic or UI prototypes to answer a concrete design question fast.
- **to-spec**: Synthesize settled decisions into a spec draft without re-interviewing, published after the scope and spec gate.
- **to-tickets**: Cut an approved spec into vertical tracer-bullet tickets with surface ownership and blocking edges.
- **implement**: Build one approved ticket with `tdd` at agreed seams, run `code-review`, and open one PR.
- **implement-spec**: Crew chief for frontiers of 2+ tickets: isolated subagent workers stacked by edge, per-PR review, bottom-up handback.
- **tdd**: Strict vertical-slice red-green loop run at approved seams.
- **code-review**: Two-axis review (Standards and Spec) in parallel subagents reported side by side.
- **pr**: Shape the pull request body with gate status, visual summary, before/after evidence, unlock, and merge danger.
- **diagnosing-bugs**: Tight repro loop, minimization, ranked hypotheses, targeted instrumentation, and gated regression fix.
- **triage**: Verify incoming issues and external PRs and write agent-ready briefs.
- **codebase-design**: Deep-module vocabulary and parallel `DESIGN-IT-TWICE.md` interface comparisons.

### Handoff

- **handoff**: Compact state into a scratch temp doc and a self-contained chat prompt that reports gates without granting them.

### Utilities

- **pushback**: Check a challenged claim with a falsifiable test before replying; stop on failure and leave preferences to the owner.
- **improve-codebase-architecture**: Audit shallow modules, implicit state machines, unenforced invariants, and out-of-policy tests; produce an HTML report and ranked JSON plan.
- **to-questionnaire**: Turn a decision you cannot answer alone into a crisp discovery questionnaire for one recipient.
- **wait-what**: Stop and re-pitch the last message in plain English using the repo glossary.
