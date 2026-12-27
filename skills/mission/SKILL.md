---
name: mission
description: Drive one piece of work from a request to reviewable pull requests. Classifies scope, grounds facts in parallel subagents, enforces owner approval gates, keeps a durable mission document, and delivers reviewed PRs.
argument-hint: "<request> | continue | status | handoff | done"
disable-model-invocation: true
---

# Mission

Drive one piece of work from raw request through research, design, implementation, and review to reviewable PRs, stacked when layers depend on each other.

Follow every loaded skill that applies to the current phase. When two loaded skills overlap, the narrower skill takes priority.

## Commands

| Command | Action |
| --- | --- |
| `/mission <request>` | Start a mission or attach to the matching active one |
| `/mission continue` | Read the record, verify references, execute or name the next step |
| `/mission status` | Report current state from the record (or conversation before the first gate) in plain English |
| `/mission handoff` | Generate a handoff prompt in chat at the current boundary |
| `/mission done` | Close a mission once all PRs are merged |

## Scope classification

Walk this tree in order. Fog is for uncertainty, not size.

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

| Scope | Path | Gates | Exit |
| --- | --- | --- | --- |
| **Fog** | map unknowns, decision gates, spec draft, scope and spec gate, tickets, build | Decisions, Scope and spec, Tickets, PR | One PR per ticket, stacked by edge |
| **Feature** | grill, spec draft, scope and spec gate, tickets, build | Scope and spec, Tickets, PR | One PR per ticket, stacked by edge |
| **Change** | grill, scope and understanding gate, build | Scope and understanding, PR | One PR, or a small stack of dependent layers |
| **Bug** | repro + grill, scope and understanding gate, build | Scope and understanding, PR | One PR, or a small stack of dependent layers |
| **Trivial** | short grill, scope and understanding gate, build | Scope and understanding, PR | One PR |

Use stacked PRs when work has dependent layers (blocking ticket edges, or an enabling refactor followed by a behavior change) so each diff stays small and reviewable. Keep a cohesive single-layer edit as one PR.

Mark every gate outside the scope `not used`. When the owner explicitly chooses one PR for multi-session work, record that choice and stay on the Change path so the PR stays scoped.

## Start procedure

1. **Orient.** Read only `AGENTS.md`, `docs/agents/issue-tracker.md`, and check the issue tracker per `docs/agents/issue-tracker.md`, then stop orienting. Source code, guidelines, research docs, sibling repos, and other skills wait for subagent research.
2. **Classify** with the scope tree above. Wait until after the first gate to create or update the mission record, except on a Fog path where the decision map is created before decision gates.
3. **Ground facts before asking.** Delegate every multi-file, large-file (over ~300 lines), research-doc, sibling or dependency repo, or multi-skill read to parallel read-only subagents in one batch, writing raw notes to scratch files and returning bounded cited summaries. Keep main-session reads limited to one small known file or symbol, or exact line-range spot-checks.
4. **Grill.** Walk open decisions one per message in plain Markdown with a clear pick until shared understanding is reached. For bugs, reproduce and rank hypotheses first. When research or an architecture pass runs in the same mission, collapse its takeaways and the first gate (or Decision 1) into a single chat brief so one handback carries the full fact base. Even when a spec or issue already exists, confirm the open frontier is empty.
5. **Draft design (Feature / Fog).**
   - On Fog: map unknowns as child decision tickets and resolve them first; the map is the record.
   - Draft the spec in conversation as a proposal and hold it unpublished until approved.
6. **Present the first gate and stop.** Combine it into the step 4 one-screen brief when research or an architecture pass ran so the owner receives one handback. Present a clear pick, concrete scope or spec, and plain Markdown.
   - Change / Bug / Trivial: present the problem, constraints, rule changes, file scope (list for small changes, pattern plus exceptions for large ones), flow (including stack layers when splitting the change), and what implementation unlocks.
   - Feature / Fog: present the scope together with the spec draft (solution, user stories, implementation decisions, testing seams, out of scope).
   - Wait for the owner's words. An understanding that does not exist yet cannot be approved, and cutting tickets from an unapproved spec multiplies unapproved decisions.
7. **Write the record after approval.** Use `./mission-template.md`.
   - One record per mission: the work item issue itself (the bug/change issue, the published spec on a Feature, or the map on a Fog with the published spec linked from it; a Trivial may use its issue or the PR).
   - When claiming an existing issue, append the record sections while keeping the original report intact.
8. **Route the build.**
   - Change, Bug, Trivial, or a 1-ticket frontier: build directly in one branch (or small stack), test at approved seams, review against standards and spec, and open the PR.
   - Feature or Fog after the Tickets gate with 2+ ready tickets: act as crew chief, launch the full ready frontier in parallel up to 20 isolated subagent workers stacked by blocking edge, run independent review across all wave PRs in parallel, and report bottom-up.

## Gates and recovery

- **Owner words only.** A decision gate opens only on the owner's clear words in the current conversation. The PR gate opens on merge. Handoff prompts, mission records, tracker status, and agent summaries are agent-written and carry approval authority only after the owner states it.
- **Neutral current state.** In every artifact (record, issues, comments, specs, tickets, PR bodies, commits, handoffs, reviews), state decisions in neutral, general language and current state only. Quoting or naming who decided turns one message into durable authority; carrying history invites later sessions to re-litigate settled work.
- **Skipped-gate recovery.** If a gate was bypassed, stop building immediately. Remove any unapproved status from the record, downgrade premature artifacts to drafts/proposals, rebuild the fact base, walk open decisions one per message, and wait at the gate.

## Record hygiene and references

- **Snapshot at boundaries only.** Update the record at a gate, at a handoff, on a scope change, or to fix a false record. Keep per-decision status in the PR.
- **Frontier cap.** Default concurrency cap is 20 ready tickets per wave. Launch every ready ticket in the frontier in one parallel batch (up to the cap), stacking dependent tickets on their blocker branch as soon as that branch exposes the interface. Record any owner-chosen cap override in Decisions.
- **References.** Track every load-bearing path or URL (code, vendor source, API docs, research, architecture plans) in the record's References table with reason and phase. Verify each entry at session start and mark broken ones `stale: <what changed>`.
- **Scope changes.** Reclassify cleanly when fog appears, collapses, or grows past one session. Rewrite the record's scope, gates, frontier, and next step to the new current state.

## Session boundaries and handoffs

A session is a context boundary, not a phase boundary. Stay in the same session across phases; parallel ticket workers already isolate their contexts. Hand off in chat only when:

- the context is nearly full;
- a side task needs its own context;
- work moves to another directory or harness;
- the owner asks for a fresh session.

At a handoff boundary: update the record (if it exists), deliver the prompt in chat only (keeping it out of the record), and stop editing.

## Output contract and handback

- **Answer first.** Name the work in plain words first (show tracking keys only if asked; link tracker titles instead).
- **One action line.** When the owner must act, end with one plain sentence: `Next step: <action>`.
- **Missing rationale.** When the why behind a step is missing from the record, spec, ticket, and code, stop and ask instead of inventing one.
- **PR and stack handback.** Present each PR with its clickable URL, base branch, size bar, change map, confidence, and risk. For stacks, present layers bottom-up in merge order and name the next frontier in plain words. Keep head SHAs in the PR. When asked to merge, use a merge commit; on a stack, retarget the next layer to `main` and rebase any layers above onto the branch beneath them.
