---
name: router
description: Workflow routing. Find the matching workflow capability and next step, then return one concrete action. Use when the next step is unclear, a workflow needs recovery, or the user asks what to do next.
---

# Router

Pick the right next step for a request, or inspect live repo and tracker state when asked "what's next", and return one concrete next action.

Route by capability label and next action. Before describing, performing, or skipping a step, check the available skills list and load the matching capability skill. If a listed capability has no matching skill in the available skills list, stop and name the missing capability instead of simulating its output because simulated process rules drop steps.

## State read order

"What's next", "what now", and "continue" are state checks grounded in the record and tracker. Walk these steps in order:

1. **Check for an active workflow.** If this conversation has an active mission or active work record, that workflow owns the phase, gate, and session-transfer decision. Read the record and return its next action. A workflow can be active before its record exists. A record reports status, and the owner's words in conversation grant a gate. Stop here when the workflow is active.
2. **Read standalone state.** Query Linear live, the current git branch, and every frontier ticket's PR:
   - Use the `rata` CLI and operations in `docs/agents/issue-tracker.md` for all tracker reads.
   - GitHub PR: `gh pr view <n> --json state,isDraft,baseRefName,mergeable,mergeStateStatus,statusCheckRollup,mergeCommit,headRefOid`
   - Treat a ticket as done only when marked completed. Cancelled or duplicate tickets leave blocking edges open.
3. **Decide the next step.** A pending gate or open stack outranks the next frontier. Match the first row that applies:

| Condition | Next step |
| --- | --- |
| A gate is pending | Owner approves the named document through one-decision-per-message calls |
| A blocking PR is a draft | Mark it ready for review |
| A blocking PR has failing checks | Fix the checks |
| A blocking PR is open and unmergeable | Rebase or resolve conflicts |
| A blocking PR is green and mergeable | Present a PR walkthrough, and the owner merges bottom-up for stacks |
| A blocking PR is closed unmerged | Walk the choice through one-decision-per-message calls |
| A stack's bottom PR just merged | Retarget next layer to `main`, fetch `origin`, rebase it onto `origin/main`, then rebase any layers above onto the branch beneath them |
| A frontier is unblocked | Run single-ticket implementation for 1 ticket or parallel multi-ticket implementation for 2+ tickets after matching the capability in the available skills list |

Stacking rule: independent work branches from `main`. Dependent work stacks on its single blocker's branch once that branch exposes the needed interface. Work with multiple blockers waits until all but one merge, then stacks on the last.

4. **Check session fit.** Stay in the current session for reviews, fixes, PRs, gates, and builds because parallel build workers already isolate parallel tickets. Recommend a session transfer only when work moves to another directory or harness, needs a side context, or prompt context reaches the gate: stop direct reading to delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. For a session transfer, use session handoff and deliver the prompt in chat.

## Answer format

- **Status orientation:** Use status summary for plain-English status summaries when no single PR walkthrough is needed.
- **PRs and stacks:** Use PR walkthrough for a ready PR. For stacks, list each PR bottom-up in merge order with clickable URL, base branch, check state, what changed, what it unlocks, and risk. Keep head SHAs in the PR.
- **Owner choices:** When the owner must choose between options, use one-decision-per-message calls and present one call at a time.
- Put the decision first in plain words. Use plain names for work and keep bare tracking keys and head SHAs in the tracker and PR.
- End with one plain sentence when the owner must act:
  `Next step: <capability or action> on <plain work name>, because <reason>, which unlocks <outcome>.`

## Context hygiene

Keep requirements grilling, specs, tickets, fog choices, and the work record in one unbroken context so they share the same mental model. Each parallel build worker starts fresh from its ticket while the crew chief holds the graph.
