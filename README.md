# Skills

Personal agent skills for one guided flow: from a request through grilling, docs, research, specs, tickets, implementation, and review to reviewable pull requests.

Built around an orchestrator/worker split to keep quality high and cost low:

- **Orchestrator (`opencode-go/kimi-k3.1-pro`)**: owns the forest (scope, architectural judgment, gates, critique loops) and writes everything you read (replies, grilling rounds, specs, tickets, glossary/ADRs, PR bodies, handoffs, architecture reports).
- **Workers (`openrouter/deepseek/deepseek-v4.1-flash-1017#max`)**: own the trees inside `explore` and `general` subagents (codebase scanning, research, debugging loops, prototyping, implementation, and raw diff reviews), iterating via `sessionID` follow-ups whenever the orchestrator pushes back.

This fork keeps the mission flow, its direct dependencies, and a small set of utilities.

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
- runs the grill with `grilling` and `domain-modeling` while workers gather repo facts;
- gates scope, spec, fog decisions, tickets, and PRs on your approval;
- runs ready frontiers up to a cap of 10 tickets in parallel workers, stacking dependent tickets by blocking edge;
- critiques worker output before review and sends revisions back to the same worker `sessionID`;
- keeps one work item record and reference index updated only at boundaries, in neutral current-state language with no history;
- ends at one PR per ticket, reported and merged bottom-up for stacks.

Commands: `/mission continue`, `/mission status`, `/mission handoff`, `/mission done`.

Handoff prompts are delivered in chat only and never pasted into durable records.

## Skills

### Setup

- **setup-agent-skills**: Configure a repo's issue tracker, triage labels, and domain doc layout once before the first mission.

### Mission

- **mission**: Drive work from request to reviewable PRs with scope classification, grilling, gates, worker delegation/critique, references, and handoffs.
- **router**: Pick the right skill or check live tracker/PR state via a worker and return the single next step.

### Flow

- **grilling**: Interview primitive. Workers gather repo facts; orchestrator works the design tree in full-frontier rounds until shared understanding is confirmed.
- **grill-me**: Stateless grill for a plan or design with no repo.
- **grill-with-docs**: Standalone grill inside a repo that updates `GLOSSARY.md` and ADRs inline.
- **domain-modeling**: Sharpen project terminology and write `GLOSSARY.md` and ADRs when warranted.
- **wayfinder**: Chart foggy work as one map issue with child decision tickets, running research workers in parallel and HITL tickets with the owner.
- **research**: Investigate questions against pinned source code and official docs in background workers, with orchestrator citation critique.
- **prototype**: Build throwaway logic or UI prototypes in a worker to answer a concrete design question fast.
- **to-spec**: Synthesize settled decisions into a spec draft without re-interviewing, published after the scope and spec gate.
- **to-tickets**: Cut an approved spec into vertical tracer-bullet tickets with surface ownership and blocking edges.
- **implement**: Build one approved ticket in a DeepSeek worker (`tdd`), critique the shape at the forest level, review, and open one PR.
- **implement-spec**: Crew chief for frontiers of 2+ tickets: isolated parallel DeepSeek workers stacked by edge, orchestrator critique, per-PR review, bottom-up handback.
- **tdd**: Strict vertical-slice red-green loop run inside implementation workers at approved seams.
- **code-review**: Parallel Standards and Spec review workers plus an orchestrator forest check on interfaces and risky hunks.
- **pr**: Orchestrator-authored PR body with gate status, visual summary, before/after evidence, unlock, and merge danger.
- **diagnosing-bugs**: Worker-driven tight repro loop, minimization, and instrumentation paired with orchestrator/owner hypotheses and gated fixes.
- **triage**: Worker-verified issue/PR triage state machine with orchestrator-authored briefs and `.out-of-scope/` tracking.
- **codebase-design**: Deep-module vocabulary and parallel `DESIGN-IT-TWICE.md` worker comparisons.

### Handoff

- **handoff**: Compact state into a scratch temp doc and a self-contained chat prompt that reports gates without granting them.

### Utilities

- **pushback**: Check a challenged claim with a falsifiable test before replying; stop on failure and leave preferences to the owner.
- **improve-codebase-architecture**: Parallel worker scan for shallow modules, implicit state machines, unenforced invariants, and out-of-policy tests, synthesized by the orchestrator into an HTML report and ranked JSON plan.
- **to-questionnaire**: Turn a decision you cannot answer alone into a crisp discovery questionnaire for one recipient.
- **wait-what**: Stop and re-pitch the last message in plain English using the repo glossary.
