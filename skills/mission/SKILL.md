---
name: mission
description: Run one guided mission from request through scope classification, evidence gathering, questioning, gates, implementation, and review to reviewable pull requests.
disable-model-invocation: true
---

# Mission

Drive one piece of work from raw request through evidence gathering with pinned citations, requirements grilling, design, implementation, and two-axis code review to reviewable PRs, stacked when layers depend on each other.

## Context discipline

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

Before running any phase, check the available skills list and load the matching capability skill if it is not already loaded. Always load the skill matching the capability label instead of simulating it from memory because capabilities carry strict process rules. If the matching capability has no skill in the available skills list, stop and name the missing capability. When multiple loaded skills overlap, the narrower specialist skill takes priority.

## Commands

| Command | Action |
| --- | --- |
| `/mission <request>` | Start a mission or attach to the matching active one |
| `/mission continue` | Read the record, verify references, execute or name the next step |
| `/mission status` | Report current state from the record (or conversation before the first gate) with the status summary capability |
| `/mission handoff` | Generate a handoff prompt at the current boundary with the session handoff capability |
| `/mission done` | Close a mission once all PRs are merged |

## Scope classification

Walk this tree in order. Fog mapping addresses uncertainty independent of size.

```text
Is something broken?
├── Yes -> Bug
└── No
    ├── Is the destination or a key decision unknown?
    │   ├── Yes -> Fog
    │   └── No
    │       ├── Does the work span more than one session or ticket?
    │       │   ├── Yes -> Feature
    │       │   └── No
    │       │       ├── Is it one obvious edit?
    │       │       │   ├── Yes -> Trivial
    │       │       │   └── No  -> Change
```

| Scope | Entry capability phases | Path | Gates | Exit |
| --- | --- | --- | --- | --- |
| **Fog** | Fog mapping, requirements grilling, one-decision-per-message calls | fog mapping, decision gates, spec drafting, scope and spec gate, ticket graph cutting, implementation | Decisions, Scope and spec, Tickets, PR | One PR per ticket, stacked by edge |
| **Feature** | Requirements grilling, one-decision-per-message calls | requirements grilling, spec drafting, scope and spec gate, ticket graph cutting, implementation | Scope and spec, Tickets, PR | One PR per ticket, stacked by edge |
| **Change** | Requirements grilling, one-decision-per-message calls | requirements grilling, scope and understanding gate, single-ticket implementation | Scope and understanding, PR | One PR, or a small stack of dependent layers |
| **Bug** | Requirements grilling, one-decision-per-message calls | reproduction diagnosis and requirements grilling, scope and understanding gate, single-ticket implementation | Scope and understanding, PR | One PR, or a small stack of dependent layers |
| **Trivial** | Short requirements grilling, one-decision-per-message calls | short requirements grilling, scope and understanding gate, single-ticket implementation | Scope and understanding, PR | One PR |

Use stacked PRs when work has dependent layers (blocking ticket edges, or an enabling refactor followed by a behavior change) so each diff stays small and reviewable. Keep a cohesive single-layer edit as one PR.

Mark every gate outside the scope `not used`. When the owner explicitly chooses one PR for multi-session work, record that choice and stay on the Change path. Keep each PR sized to the recorded scope.

Optional detours: evidence gathering with pinned citations (missing facts), limit verification (claimed tool, API, or library limits), API and module boundary design, architecture survey (full pass before requirements grilling, writing its full report and index to temp and collapsing its brief into the mission's opening brief so one handback carries the full fact base), runnable prototyping (question needs runnable code), behavior-preserving simplification (deletion and cleanup).

## Start procedure

1. **Orient.** Use the context discipline above and check the tracker for an existing matching issue using the `rata` CLI operations named in `docs/agents/issue-tracker.md`.
2. **Classify** with the scope tree above. Hold the mission record until after the first gate. The one exception is a Fog path, where fog mapping creates its map before decision gates.
3. **Ground facts before asking.** When facts are missing, the codebase is unfamiliar, or the request spans multiple files, large files, evidence docs, sibling or dependency repos, or multiple capabilities, launch one parallel batch of read-only subagents across every disjoint unknown before asking questions. Grounding facts in parallel saves rounds and keeps questions accurate.
4. **Grill.** Run requirements grilling and one-decision-per-message calls, plus reproduction diagnosis for a Bug, limit verification for a claimed limit, API and module boundary design when designing module or API shape, or architecture survey for a full architecture pass. When architecture survey or evidence gathering with pinned citations runs in the same mission, collapse the available architecture brief, evidence takeaways, and the first gate or Decision 1 into a single chat brief so one handback carries the full fact base. Even when a spec or issue already exists, run a short requirements grilling to confirm the open frontier is empty.
5. **Draft design (Feature / Fog).**
   - On Fog, run fog mapping and resolve every decision ticket first. The map is the record.
   - Run spec drafting, draft the spec in conversation as a proposal, and hold it unpublished until the gate passes.
6. **Present the first gate and stop.** Combine it into the step 4 one-screen brief when an architecture survey or evidence gathering with pinned citations ran so the owner receives one handback. Use one-decision-per-message gate conventions with a clear pick, concrete scope or spec, and plain Markdown.
   - Change / Bug / Trivial: present the problem, constraints, rule changes, file scope (list for small changes, pattern plus exceptions for large ones), flow (including stack layers when splitting the change), and what implementation unlocks.
   - Feature / Fog: present the scope together with the spec draft (solution, user stories, implementation decisions, testing seams, out of scope).
   - Wait for the owner's words. Gate approval waits for an understanding that exists and the owner's words. Cutting tickets from an unapproved spec multiplies unapproved decisions.
7. **Write the record after approval.** Use `./mission-template.md`.
   - One record per mission lives in the work item issue itself. The work item is the bug or change issue, the published spec on a Feature, or the map on a Fog with the published spec linked from it. A Trivial mission may use its issue or the PR.
   - When claiming an existing issue, append the record sections below the original report and preserve the original report.
8. **Route the build.**
   - Change, Bug, Trivial, or a 1-ticket frontier: run single-ticket implementation.
   - Feature or Fog after ticket graph cutting and the Tickets gate, with 2+ ready tickets: run parallel multi-ticket implementation. The mission session acts as crew chief, launches the ready frontier up to the 20-ticket frontier cap in batches of 5 to 16 isolated subagent workers stacked by blocking edge, reviews each wave branch with two-axis code review before opening its PR, and reports bottom-up.

## Phase contracts

| Phase | Capability label | Produces | Feeds gate |
| --- | --- | --- | --- |
| Classify | Mission orchestration | Scope and flow | Scope and understanding |
| Map | Fog mapping | Decision map | Decision gates |
| Architecture survey | Architecture survey, API and module boundary design, behavior-preserving simplification | Full report, JSON candidate index, and combined one-screen brief | Scope and understanding |
| Research | Evidence gathering with pinned citations | Cited findings marked not source of truth | Scope and understanding |
| Limits | Limit verification | Evidence-backed seam and spike plan | Scope and understanding |
| Diagnosis | Reproduction diagnosis | Reproducible failure and ranked hypotheses | Scope and understanding |
| Grill and gates | Requirements grilling and one-decision-per-message calls | Shared understanding, settled decisions | Scope and understanding |
| Prototype | Runnable prototyping | Answer to a runnable question | Scope and understanding |
| Spec | Spec drafting, API and module boundary design | Spec draft (published after approval) | Scope and spec |
| Tickets | Ticket graph cutting | Ticket graph with surface ownership and edges | Tickets |
| Build | Single-ticket implementation (1) or parallel multi-ticket implementation (2+), test-first development, Effect v4 implementation guidance for Effect repos, behavior-preserving simplification when warranted | Code and PRs, one per ticket, stacked by edge | PR |
| Review | Two-axis code review, behavior-preserving simplification | Standards and Spec findings | PR |
| PR | PR body shaping, PR walkthrough | PR body and one-screen brief (bottom-up for stacks) | PR |
| Status | Status summary | Short plain-English status summary | Current gate |
| Handoff | Session handoff, status summary | Next-session chat prompt | Current gate |

## Gates and recovery

- **Owner words only.** Require the owner's clear words in the current conversation to open a decision gate because agent-written records can otherwise approve their own work. The PR gate opens on merge. Handoff prompts, mission records, tracker status, and agent summaries carry approval authority only after the owner states it.
- **Neutral current state.** State decisions in every artifact (record, issues, comments, specs, tickets, PR bodies, commits, handoffs, reviews) in neutral, general language and as current state. Neutral wording prevents one message from becoming durable authority, and omitting history stops later sessions from re-litigating settled work.
- **Skipped-gate recovery.** If a gate was bypassed, stop building immediately. Remove any unapproved status from the record, downgrade premature artifacts to drafts or proposals, rebuild the fact base, run requirements grilling and walk open decisions one at a time with one-decision-per-message calls, and wait at the gate. Stop there and wait for the owner's words, and ask for the specific decision needed.

## Record hygiene and references

- **Snapshot at boundaries only.** Update the record at a gate, at a handoff, on a scope change, or to fix a false record. Put status commentary in the PR and keep the record at boundary snapshots.
- **Frontier cap.** The frontier cap is 20 ready tickets per wave and workers launch in batches of 5 to 16. Launch every ready ticket in the frontier in parallel (up to the 20-ticket cap), stacking dependent tickets on their blocker branch as soon as that branch exposes the interface. Record any owner-chosen cap override in Decisions.
- **References.** Track every load-bearing path or URL (code, vendor source, API docs, evidence notes, architecture plans) in the record's References table with reason and phase. Verify each entry at session start and mark broken ones `stale: <what changed>`.
- **Scope changes.** Reclassify cleanly when fog appears, collapses, or grows past one session. Rewrite the record's scope, gates, frontier, and next step to the new current state. Leave old scope out of the record because the record reflects current state.

## Session boundaries and handoffs

Sessions are context boundaries, so keep each phase inside one session. Parallel multi-ticket implementation workers already isolate parallel ticket contexts. Use session handoff only when:

- prompt context reaches the gate: stop direct reading to delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first.
- a side task needs its own context.
- work moves to another directory or harness.
- the owner asks for a fresh session.

At a handoff boundary, update the record if it exists, deliver the prompt in chat with session handoff while keeping it out of the record, and stop editing.

## Output contract and handback

- **Answer first.** Name the work in plain words before any status block, progress trail, mission header, or bare tracking key. Link tracker titles and show bare keys only when asked.
- **Status replies.** Use the status summary capability for `/mission status` and orientation check-ins.
- **One action line.** When the owner must act, end with one plain sentence: `Next step: <action>`.
- **Missing rationale.** When the why behind a step is missing from the record, spec, ticket, and code, stop and ask for the why because invented rationale becomes a false record.
- **PR and stack handback.** Use PR walkthrough to present each PR (clickable URL, base branch, size bar, change map, confidence, risk). For stacks, present layers bottom-up in merge order and name the next frontier in plain words. Keep head SHAs in the PR. When asked to merge, use a merge commit. On a stack, retarget the next layer to `main` and rebase any layers above onto the branch beneath them.
