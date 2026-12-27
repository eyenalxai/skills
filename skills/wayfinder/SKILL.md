---
name: wayfinder
description: Fog mapping. Chart an uncertain multi-session effort as one map issue with child decision tickets and resolve them until the path to build is clear. Use when the destination or a key decision is unknown.
---

# Wayfinder

Chart a large, uncertain effort as one **map** issue on the repo's tracker, with child **decision tickets**. Resolve tickets until the destination and path are clear enough for spec drafting or a build flow.

## Main-context rule

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## Scope and purpose

Use fog mapping for grand ideas and multi-session efforts where the destination, architecture, or key decisions need mapping before implementation begins.

Fog mapping is a mapping and decision flow. Its outputs are the map issue, child decision tickets, cited research findings, and resolved decisions. Implementation happens afterward in a build flow through mission orchestration, single-ticket implementation, or parallel multi-ticket implementation unless the map's **Notes** explicitly sets an implementation target.

If the path already looks clear after inspecting the request, stop and tell the owner that this fits a direct Feature or Change without a map, so the owner chooses the next flow.

## Supporting capabilities

- When unknowns block good questions, use evidence gathering with pinned citations and the parallel investigation swarm to fan out read-only research subagents across every disjoint angle such as codebase reality, pinned dependencies, primary specs, prior art, and edge cases. Verified facts ground the map and requirements grilling.
- Use requirements grilling and one-decision-per-message calls for owner calls, runnable prototyping for runnable questions, and limit verification when testing a claimed tool, API, or library limit.

## Tracker and writing rules

- Read the tracker doc's "Fog mapping operations" section first. If a tracker is missing, stop and ask the owner to set one up. Use the `rata` CLI for every Linear operation per `docs/agents/issue-tracker.md`, running `rata status` first and fixing auth or link errors before continuing.
- **Neutral current state.** State settled facts and decisions in neutral, general language reflecting current state only, so later sessions see settled facts instead of history.
- **Refer by title.** Name maps and tickets by title (with the URL inside the markdown link) in every owner-facing line and in `Decisions so far`, so the owner scans names instead of tracker keys.
- **Labels.** Label the map issue `Map`. Give each child ticket exactly one type label (`Research`, `Prototype`, `Grilling`, or `Task`) so decision tickets stay distinct from build tickets.
- **Claiming and blocking.** Assign a ticket to yourself before starting it so concurrent sessions stay off it. Wire native tracker blocking edges, using body references only if the tracker lacks native edges. The **frontier** is open, unblocked, unclaimed child tickets in map order.

## Ticket types

Every ticket is **HITL** (resolved live with the owner) or **AFK** (runs alone):

| Label | Mode | How it resolves |
| --- | --- | --- |
| `Grilling` | HITL (default) | Resolve live with the owner using requirements grilling and one-decision-per-message calls |
| `Research` | AFK | Spawn a parallel subagent using evidence gathering with pinned citations and the parallel investigation swarm, mark findings with the "Do not use as source of truth" warning banner, push to a throwaway `findings/<name>` branch, and link it from the ticket |
| `Prototype` | HITL | Use runnable prototyping to build a rough throwaway artifact for the owner to react to, and link it as an asset |
| `Task` | AFK or HITL | Prerequisite unblocking a decision (provisioning access, migrating sample data). Execute directly if AFK, or hand the owner a precise checklist if HITL |

## Fog vs. ticket vs. out of scope

```text
Is this work past the stated Destination?
├── Yes -> Out of scope (close any ticket, record one line with reason)
└── No
    ├── Can you phrase the exact question now (even if blocked)?
    │   ├── Yes -> Child ticket (wire blocking edges)
    │   └── No  -> Not yet specified (fog; keep coarse until frontier clears it)
```

## Map and ticket templates

The map is a low-resolution index loaded once per session. Query open child issues for the live ticket list, and record each decision once in its ticket with a one-line gist and link on the map.

```markdown
## Destination

<1-2 lines: what the end of this map produces (spec, locked decision, or target change).>

## Notes

<Domain, capabilities every session must apply, standing preferences.>

## Decisions so far

- [<closed ticket title>](link): <one-line gist>

## Not yet specified

<Coarse fog still in scope, excluding decided, ticketed, or out-of-scope items.>

## Out of scope

<Ruled past the destination, with one-line reason and link if a ticket was closed.>
```

Child ticket body (sized to one session, holding only the question so the ticket stays clean until resolved):

```markdown
## Question

<The exact decision or investigation this ticket resolves.>
```

## Mode 1: chart the map

Start with a loose or grand idea. Charting maps the terrain and finishes in one session.

1. **Ground facts first.** When facing technical unknowns, launch one parallel batch of read-only research subagents through evidence gathering with pinned citations and the parallel investigation swarm across disjoint tracks so requirements grilling starts from verified facts.
2. **Pin the destination.** Use requirements grilling and one-decision-per-message calls to settle the destination first. It defines scope.
3. **Sweep breadth-first.** Grill across the space to surface open decisions and first steps. If no fog remains, stop and tell the owner this fits a direct Feature or Change without a map.
4. **Create the map** (`Map`) with Destination, Notes, empty Decisions so far, and coarse fog in Not yet specified.
5. **Create tickets, then wire edges.** Create all specifiable child issues first so real IDs exist, then wire blocking edges and cross-references in a second pass (placeholder `#<n>` numbers can auto-link to wrong issues).
6. **Launch all `Research` tickets in parallel.** For every `Research` ticket just created, spawn a read-only research subagent using evidence gathering with pinned citations in one parallel batch, pushing findings to a throwaway `findings/<name>` branch linked from the ticket.
7. **Stop and hand back.** Present the map, initial findings, and ready frontier to the owner.

## Mode 2: work through the map

Start with a map URL or number. An optional ticket narrows the work, and if it is omitted, pick the first frontier ticket in map order. Resolve one HITL ticket per session so the decision stays coherent, and fan out all unblocked `Research` tickets in parallel.

1. **Open the map.** Read the index only, and fetch specific closed or related ticket bodies on demand.
2. **Claim the ticket** by assigning it before doing any work.
3. **Resolve by label.** Read its type label (`Research`, `Prototype`, `Grilling`, or `Task`) and apply any capabilities listed in the map's Notes. Default to requirements grilling and one-decision-per-message calls when unsure.
4. **Record resolution.** Post the answer as a neutral resolution comment, link assets directly, close the ticket, and append the one-line gist and link to the map's `Decisions so far`.
5. **Update the map.** Graduate newly clear fog into child tickets using the create-then-wire order, and remove those items from `Not yet specified`. Close and move to `Out of scope` any ticket now past the destination. Update or close tickets invalidated by the decision.

Expect concurrent edits from other sessions working unblocked frontier tickets.
