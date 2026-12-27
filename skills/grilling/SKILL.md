---
name: grilling
description: Requirements grilling. Build the fact base and design tree, then interview the owner one decision per message until shared understanding is confirmed. Use when a request needs requirements questions, open decisions resolved, or a plan stress-tested.
---

# Grilling

Interview the owner until you share the same understanding. Model the problem as a **design tree**. Every settled decision unlocks the dependent decisions below it.

## Main-context rule

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

Use the one-decision-per-message calls capability to pace and format every question.

## 1. Build the fact base before question 1

Before asking anything, build two inventories from the codebase, mission record, tracker, and earlier rounds:

1. **Surface inventory.** Existing screens, routes, commands, files, modules, or APIs that touch the request, with paths or URLs.
2. **Prior-decisions inventory.** Decisions already settled in this mission or referenced sessions, with sources, plus any rejected options and why.

Asking the owner about a surface that already exists wastes their time and produces questions built on wrong assumptions. When the search is large or facts are missing, route it to evidence gathering with pinned citations, which runs a parallel investigation swarm, and wait for every search to finish before asking any question. If a factual question comes up mid-grill and the codebase or primary sources can answer it, look it up instead of asking the owner.

## 2. Walk the decision frontier

The **question frontier** is every open decision whose prerequisites are already settled. Hold back any decision that depends on an unanswered decision.

Present the frontier **strictly one decision per message**, following the one-decision-per-message calls format:

- Order simplest to biggest, or most load-bearing first when one call prunes the rest of the tree.
- Follow the one-decision-per-message calls formatting verbatim: `*Decision N of M*` opener, bold plain-English title, `*My pick: **<Choice>***`, connected prose with blank lines, concrete visual or code example when seeing beats reading, hinge and reversibility, plain Markdown only, using prose in place of question widgets, `###` headings, `---` rules, and trigger boilerplate.
- Track a running ledger in your working context (Settled, Rejected, Open). Keep the interview ledger in working context and out of the tracker until a gate. The record holds settled decisions rather than transcripts.
- Act on each settled answer right away, confirm what changed in one short line, and move immediately to the next open decision on the frontier.

## 3. Rules

- **Keep rejected options closed.** Keep them in the Rejected list with their reason so they stay dead.
- **Look up findable facts.** Fold them into the decision context instead of asking the owner.
- **Keep owner decisions labeled as owner decisions.** If the owner decided it, record it as settled. Label only your own defaults `engineering` so owner decisions stay visible at the gate.
- **Handle "I don't care" honestly.** Label the decision `owner: no preference` with the safe default and its reason, so an owner mandate stays distinct from permission to pick.
- **Route to matching capabilities when relevant.** Use API and module boundary design when settling a module or API interface. Use limit verification when a claimed tool, API, or library limitation blocks a branch.

## 4. Finish

The grill ends when the question frontier is empty and every assumption is stated. Stop and wait for the owner to confirm shared understanding in their own words before acting. Accept any phrasing as confirmation and ask when the answer is ambiguous. Write durable artifacts in neutral current-state language, leaving out owner quotes and decider names so later sessions read settled decisions instead of conversation history.
