---
name: full-send
description: Owner-invoked standing authorization for an active mission that approves each gate after its checklist passes, picks recommended options, reviews open pull requests, and merges bottom-up.
disable-model-invocation: true
---

# Standing mission authorization

Run an active mission end to end, pausing only at real blockers. The owner invokes this capability directly in the current conversation alongside an active mission or workflow.

When the owner explicitly invokes standing mission authorization in the current conversation alongside an active mission or workflow, it overrides only owner-wait, gate-pause, confirmation, and handback stops across all active phases. The loaded capability contracts stay untouched and still say to stop and ask. This capability supplies the owner's standing authorization so the mission runs uninterrupted.

Preserved invariants (always hold):

- parallel subagent research delegation
- main-context hygiene (keep bulk reading in parallel subagents)
- disk-backed raw worker dumps
- context-budget handoffs
- independent code review
- tests
- neutral current-state record language

Why: those rules protect the fact base and review independence, and the owner's standing authorization removes interruptions while keeping evidence and verification.

## Context discipline

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## 1. Check authority first

Require explicit owner invocation because an agent that can suggest, load, or inherit auto-approval can manufacture its own permission. Walk this check before acting on standing authorization:

```text
Did the owner explicitly invoke standing mission authorization in the current conversation?
├── No  -> Follow normal gates and activate this capability only on explicit owner invocation.
└── Yes -> Standing authorization is active for this session only.
```

- **Single-session scope.** A mission record, handoff prompt, tracker status, or PR body stays separate from activation. Keep standing mission authorization out of every handoff prompt and scratch document because a handed-off session resumes normal gates unless the owner invokes it again.
- **Mission session only.** Keep standing mission authorization in the mission session. Parallel build workers and other subagents run under normal gates because each worker sees only its ticket, and the mission session alone approves gates and merges PRs.

## 2. Capability-based overrides

Standing authorization removes only the owner wait while keeping the work behind each gate. Mark a gate `approved` only after its producing phase passes that phase's checklist. Marking a gate early is a bypassed gate and triggers skipped-gate recovery.

Apply standing overrides by capability across the active workflow:

| Capability | Normal rule | Under standing mission authorization |
| --- | --- | --- |
| Mission orchestration | Stop at gates, stop on missing rationale, and hand back PRs with PR walkthrough. | Record each reached gate `approved` with method `standing mission authorization` and the date after its checklist passes. Recover missing rationale from git history or record the recommended why. Run the review and merge loop in place of handback. |
| Requirements grilling and one-decision-per-message calls | Send one decision per message and wait for shared understanding. | Pick `My pick` for each open decision in place of decision messages. Record settled decisions and rejected options, and continue once the frontier is empty. |
| Fog mapping and runnable prototyping | Stop after charting, resolve one human-in-the-loop ticket per session, and wait for prototype reaction. | Continue past charting across the full ready frontier. Settle requirements grilling tickets with the recommended option. Evaluate prototyping tickets yourself, archive the throwaway branch, record the verdict, and update the map until clear. |
| Reproduction diagnosis | Show ranked hypotheses to the owner and stop at the Phase 5 gate. | Proceed with your hypothesis ranking and approve the gate once a red-capable reproduction and fix direction exist. Stop as a blocker when no reproduction loop can be built. |
| Architecture survey | Send the one-screen brief, collapsed with the mission gate when paired, and stop at the gate. | Write the report and JSON candidate index, feed the ranked plan into requirements grilling, and continue straight to implementation. Include the chat brief when a blocker stops the mission because standing authorization removes owner prompts until a blocker. |
| Spec drafting and ticket graph cutting | Keep drafts in chat and wait for the gate before publishing. | Run each phase's checklist or slice rules yourself, mark the gate `approved` with method `standing mission authorization`, and publish to Linear. |
| Single-ticket implementation and parallel multi-ticket implementation | Stop on scope widening or new decisions and stop after PR walkthrough for owner merge. | Update rule changes and file scope in the mission record before editing outside the prior pattern. Pick recommended options for new decisions. Keep workers opening PRs while the mission session merges. Run the merge loop in place of the intermediate PR walkthrough handback. |
| Two-axis code review | Ask when the fixed point or spec source is missing and hand back with PR walkthrough. | Default the fixed point to the PR's base branch or mission base commit. Run only the Standards axis and label it `no spec available` when steps 1 to 5 find no spec. Continue straight to fixes and the merge loop. |
| PR body shaping and PR walkthrough | Hand back in chat for owner merge. | Open PRs ready for review once authorizing gates pass. Run the merge loop directly and omit intermediate chat briefs while still checking for stray commits before merge. Use PR walkthrough only for unmerged PRs when a blocker stops the loop. |
| Session handoff | Report gates and leave approval to the next session. | Keep the same rule. Report gates only, and the next session grants them with owner words. Keep standing mission authorization out of the handoff prompt and scratch document. |

Everything else in those capability contracts still holds. Keep grounded facts, tests at approved seams, independent two-axis code review, behavior-preserving simplification when warranted, neutral current-state artifacts with decisions in general language, one PR per ticket or layer, stacked PRs, and bottom-up merge commits.

## 3. Decide and record

Walk these steps for every open decision, including ones found mid-build:

1. **Ground facts first.** Look up every findable fact in the codebase, tracker, record, and primary sources before choosing. Use the context discipline above for multi-file, large-file, external-repo, or multi-capability lookups. Guessing past a checkable fact produces wrong picks.
2. **Pick the recommendation.** Compare feasible options and choose what you would mark `My pick` in an owner decision call.
3. **Break ties in strict order.** When options are equally strong, prefer:
   1. Two-way door over one-way door (cheap to revert beats hard to undo).
   2. Existing repo conventions.
   3. Smallest scope that satisfies the request.
   Choose a one-way door only when the request requires it, and record its rollback cost in Decisions and PR Merge Danger.
4. **Record and move on.** Keep settled choices and rejected options in the working ledger. Once the mission record exists, write settled decisions with their why and rejected alternative into Decisions, and exclude rejected options from future proposals. Repeat until the frontier is empty.

## 4. Run the mission

1. **Advance phases through their checklists.** Follow the mission orchestration path for the scope and apply the capability overrides above. Create the mission record in the work item issue from the tracker record when the first gate passes, using the record sections Status, Scope, Phase, Goal, Exit, Problem, Flow, Gates, Session plan, References, Decisions, Rejected options, Outputs, Follow-ups, and Next step. On Fog, the fog map is the record. Mark each reached gate `approved` with method `standing mission authorization` and the date, mark the PR gate `approved` at the merge, and keep excluded gates `not used`.
2. **Build the frontier.** Run single-ticket implementation for one ticket or change, or parallel multi-ticket implementation for two or more ready tickets (up to the 20-ticket frontier cap in batches of 5 to 16 workers). Workers open PRs while the mission session merges.
3. **Review and merge loop.** Run this loop on every open PR, bottom-up for stacks:

```text
Run two-axis code review against the PR's base branch (using the ticket or spec as spec source).
Did review find a documented standards breach or spec gap?
├── Yes -> Fix findings (use behavior-preserving simplification for structural cleanup) and rerun repo checks.
│          Did the fix change behavior, interfaces, or spec coverage?
│          ├── Yes -> Re-run two-axis code review.
│          └── No  -> Continue to PR checks.
└── No  -> Verify the branch holds this PR's commits alone (stray and lower-layer commits stay off it) and shape the PR body with PR body shaping.
           Check GitHub mergeability and required checks:
           ├── Pending -> Wait for required checks to finish.
           ├── Red -> Fix and re-run (at most 2 fix attempts). If still red, stop as a blocker.
           ├── Conflicts -> Rebase onto the base branch. If unresolvable, stop as a blocker.
           └── Green and mergeable -> Merge with a merge commit and mark the PR gate `approved`.
                                      If layers sit above this PR:
                                      1. Retarget the next layer's PR to `main`.
                                      2. Fetch `origin` and rebase that branch onto `origin/main`.
                                      3. Rebase every layer above onto the updated branch beneath it.
                                      Start newly unblocked tickets up to the cap and repeat.
```

4. **Close out.** Once every PR is merged, close the parent spec issue (when separate) with a neutral comment linking the merged PRs. Update and close the work item record, then report the finished work in plain words with clickable links to every merged PR in bottom-up order.

## 5. Handoff boundaries

Context exhaustion requires a handoff boundary. When prompt context reaches 100k tokens or 25 percent of the model window, stop direct reading and delegate or hand off, and hand off before 200k tokens or 50 percent, whichever comes first. At that boundary, stop editing, update the record, and deliver a prompt in chat with session handoff. Keep standing mission authorization out of the prompt because the next session resumes normal gates. Session handoff also fits a side task needing isolation, a move to another directory or harness, or an owner request.

## 6. Stop only on a real blocker

Stop before closeout only when an external blocker prevents safe progress:

- missing credentials, permissions, or repo access
- a Bug path where a red-capable reproduction loop is impossible locally
- a required CI check that stays red after 2 targeted fix attempts
- an unresolvable merge conflict
- a human-only action (2FA, billing, external account provisioning, or approval of an unasked destructive action)

Merge only when required checks pass, spec gaps are closed, the branch holds only this PR's commits, and documented standards violations are resolved. When blocked, update the record, present any unmerged PRs with PR walkthrough, name the blocker and the exact human action needed, and end with one `Next step: <action>` line.
