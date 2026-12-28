# Skills

Personal agent skills for one guided flow: from a request through research, grilling, specs, tickets, implementation, and review to reviewable pull requests. Includes the workflow skills it builds on, vendored here and taking priority wherever they overlap the mission flow.

This fork keeps the mission flow, its direct dependencies, the workflow skills, and a small set of utilities. No plugin, no release tooling, and no upstream contribution scaffolding. All skills live flat under `skills/<name>/`.

## Install

Universal agent only:

```sh
bunx --bun skills add eyenalxai/skills -g -s '*' -a universal -y
```

## Workflow skills (vendored, take priority)

Kept in `skills/` like every other skill:

- **research**: Multi-stage parallel read-only subagent fan-out, lossless strong-pass synthesis, and pinned-source verification (consumed by `mission`, `wayfinder`, `simplify`, `api-design`, and `first-principles`; findings files open with "Do not use as source of truth").
- **decisions**: Strictly one decision per message in plain Markdown, pick-first (used by `grilling` and gates).
- **api-design**: Six lenses for API and module boundary design and auditing (loaded by `improve-codebase-architecture`, `grilling`, `implement`, `tdd`, `codebase-design`).
- **simplify**: Behavior-preserving deletion of unnecessary concepts, state, and indirection (used during build and review when warranted).
- **first-principles**: Breaking through claimed tool, API, or library limitations (loaded from `diagnosing-bugs`, `research`, `grilling`).
- **catch-up**: Short plain-English status summaries (used by `/mission status` and `handoff`).
- **pr-brief**: One-screen PR or stack walkthrough with verdict, size bar, Mermaid change map, confidence, and risk (used for PR handback after `pr`).
- **effect**: Production Effect v4 TypeScript guide (loaded when touching Effect code).

## Entry point

Run `/setup-agent-skills` once per repo before the first mission. It records Linear issue tracking conventions and triage labels under `docs/agents/`, and adds an `## Agent skills` block to `AGENTS.md`.

```text
/mission <request>
```

A mission:

- offloads orientation (tracker state, matching issues, surfaces, and reference checks) to a fresh read-only subagent;
- classifies scope into three paths: Direct (Change, Bug, Trivial), Spec (Feature), or Fog (`wayfinder`);
- grounds facts with `research` (parallel read-only subagents + lossless synthesis) before asking questions;
- runs the grill with `grilling` and `decisions` (one decision per message);
- gates scope, spec, fog decisions, tickets, and PRs on owner approval;
- builds a 1-ticket frontier with `implement` and a 2+ ticket frontier with `implement-spec` (up to 20 isolated workers, stacked by blocking edge), handing off only when work travels or context fills up;
- keeps one work item record updated only at boundaries, in neutral current-state language with no history;
- ends at one PR per ticket or layer (stacked when dependent), shaped by `pr`, presented with `pr-brief`, and merged bottom-up for stacks.

Commands: `/mission continue`, `/mission status`, `/mission handoff`, `/mission done`.

Handoff prompts are delivered in chat only and never pasted into durable records.

## Skills

### Setup

- **setup-agent-skills**: Configure a repo for Linear issue tracking, GitHub pull requests, and triage labels once before the first mission.

### Mission

- **mission**: Drive work from request to reviewable PRs with subagent orientation, three-path classification, research, grilling, gates, and build routing.
- **full-send**: Owner-invoked mode for `mission` that approves every gate after its checklist passes, picks recommended options, reviews each PR, and merges bottom-up without prompts.

### Flow

- **grilling**: Build the fact base via read-only subagents and walk the design tree one decision per message via `decisions` until shared understanding is confirmed.
- **wayfinder**: Chart foggy work as one map index with child decision tickets, resolving them until the path to build is clear.
- **research**: Investigate questions against pinned source code and primary docs with multi-stage parallel read-only subagents and lossless strong-pass synthesis, writing findings marked not source of truth.
- **prototype**: Build throwaway logic or UI prototypes to answer a concrete design question fast.
- **to-spec**: Synthesize settled decisions into a spec draft without re-interviewing, published after the scope and spec gate.
- **to-tickets**: Cut an approved spec into vertical tracer-bullet tickets with surface ownership and blocking edges.
- **implement**: Canonical single-ticket worker build contract plus standalone review and PR handback (`tdd`, `simplify`, `code-review`, `pr`, `pr-brief`).
- **implement-spec**: Crew chief for frontiers of 2+ tickets: isolated workers following `implement`, stacked by edge, parallel wave review, bottom-up `pr-brief` handback, and post-merge stack rebasing.
- **tdd**: Strict vertical-slice red-green loop run at approved seams.
- **code-review**: Two-axis review (Standards and Spec) in parallel fresh subagents reported side by side.
- **pr**: Shape a pull request body (single or stacked) with gate status, visual summary, before/after evidence, unlock, and merge danger, handing back via `pr-brief`.
- **diagnosing-bugs**: Tight repro loop, minimization, ranked hypotheses, targeted instrumentation, and gated regression fix.
- **triage**: Verify incoming issues and external PRs and write agent-ready briefs.
- **codebase-design**: Deep-module vocabulary, dependency-category seam rules, and parallel `DESIGN-IT-TWICE.md` interface comparisons, paired with `api-design`.

### Workflow

- **decisions**: Strictly one decision per message in plain Markdown, pick-first, used by `grilling` and gates.
- **catch-up**: Short plain-English status summaries for `/mission status` and `handoff`.
- **api-design**: Six lenses for API and module boundary design and auditing.
- **simplify**: Behavior-preserving deletion of unnecessary concepts, state, and indirection.
- **first-principles**: Breaking through claimed tool, API, or library limitations via `research`.
- **pr-brief**: One-screen PR or stack walkthrough with verdict, size bar, change map, confidence, and risk.
- **effect**: Production Effect v4 TypeScript guide.

### Handoff

- **handoff**: Compact state into a self-contained chat prompt (and optional temp scratch doc) that reports gates without granting them.

### Utilities

- **pushback**: Check a challenged claim with a falsifiable test before replying; stop on failure and leave preferences to the owner.
- **improve-codebase-architecture**: Audit shallow modules, implicit state machines, unenforced invariants, and out-of-policy tests with `api-design` and `simplify`; write the full Markdown report and ranked JSON candidate index to the OS temp directory marked not source of truth, and send a one-screen brief in chat (collapsing into one brief with `mission`).
- **to-questionnaire**: Turn a decision you cannot answer alone into a crisp discovery questionnaire for one recipient.
- **wait-what**: Stop and re-pitch the last message in plain English.
