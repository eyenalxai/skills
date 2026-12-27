---
name: full-send
description: "Owner-invoked hands-off mode. Approves every gate after its checklist passes, picks recommended options, and reviews and merges PRs bottom-up."
disable-model-invocation: true
---

# Full-send

Run the active workflow end to end, pausing only on real blockers. The owner activates this skill directly in the current conversation.

When active, `full-send` overrides owner-wait, gate-pause, decision-prompt, and intermediate handback stops across all active phases. Other loaded skills stay untouched; this skill supplies standing authorization so work runs uninterrupted.

**Always preserved:** parallel subagent research delegation, main-context hygiene, disk-backed raw worker dumps, context-budget handoffs, independent code review, tests at approved seams, and neutral current-state records. Why: standing authorization removes interruptions while keeping evidence and review intact.

## 1. Check authority first

```text
Did the owner explicitly invoke `full-send` in the current conversation?
├── No  -> Follow normal gates.
└── Yes -> Standing authorization is active for this session only.
```

If an agent can suggest, load, or inherit an auto-approval mode, it can manufacture its own permission.

- **Single-session scope.** Keep `full-send` out of mission records, handoff prompts, scratch docs, tracker status, and PR bodies; a handed-off session resumes normal gates unless the owner invokes `full-send` again.
- **Coordinating session only.** Keep `full-send` in the main session; parallel build workers open PRs under normal rules while only the main session approves gates and merges PRs.

## 2. Standing overrides

Standing authorization removes the owner wait while keeping every checklist behind each gate. Mark a gate `approved` with method `full-send` and the date only after its checklist passes.

- **Decisions:** Pick your recommended option for every open decision, record settled choices and rejected alternatives, and continue once the frontier is empty.
- **Fog, bugs, and audits:** Resolve decision tickets with recommended picks, evaluate prototypes and archive throwaway branches, proceed with ranked bug hypotheses once a red-capable repro exists, and feed temp architecture reports straight into the build.
- **Specs and tickets:** Run each checklist yourself, mark the gate `approved` with method `full-send`, and publish to the tracker.
- **Build, review, and merge:** Update file scope in the record before editing outside the prior pattern. Skip intermediate chat PR briefs during the merge loop; present unmerged PRs only when a blocker stops the loop.
- **Handoff:** When context is nearly full, update the record and deliver a handoff prompt in chat without mentioning `full-send`.

## 3. Decide and record

1. **Ground facts first.** Delegate multi-file, large-file (over ~300 lines), external-repo, and multi-skill lookups to parallel read-only subagents writing raw notes to scratch files. Guessing past a checkable fact produces wrong picks.
2. **Pick the recommendation.** Compare feasible options and choose your top pick.
3. **Break ties in strict order:** (1) two-way door over one-way door, (2) existing repo conventions, (3) smallest scope that satisfies the request. Record rollback cost for any required one-way door in Decisions and PR Merge Danger.
4. **Record and move on.** Write settled decisions with their why and rejected alternative into Decisions once the record exists, and repeat until the frontier is empty.

## 4. Review and merge loop

Run this loop on every open PR, bottom-up for stacks:

```text
Run independent review against the PR's base branch (using the ticket or spec as spec source).
Did review find a documented standards breach or spec gap?
├── Yes -> Fix findings, simplify if warranted, and rerun repo checks.
│          Did the fix change behavior, interfaces, or spec coverage?
│          ├── Yes -> Re-run review.
│          └── No  -> Continue to PR checks.
└── No  -> Verify the branch holds only this PR's commits and shape the PR body.
           Check GitHub mergeability and required checks:
           ├── Pending -> Wait for required checks to finish.
           ├── Red -> Fix and re-run (at most 2 attempts); if still red, stop as a blocker.
           ├── Conflicts -> Rebase onto the base branch; if unresolvable, stop as a blocker.
           └── Green and mergeable -> Merge with a merge commit and mark the PR gate `approved`.
                                      If layers sit above this PR:
                                      1. Retarget the next layer's PR to `main`.
                                      2. Fetch `origin` and rebase onto `origin/main`.
                                      3. Rebase every layer above onto the branch beneath it.
                                      Start newly unblocked tickets up to the cap and repeat.
```

Once every PR is merged, close the parent spec issue (when separate) with a neutral comment linking the merged PRs, close the work item record, and report the finished work with clickable links in bottom-up order.

## 5. Stop only on a real blocker

Stop before closeout only on an external blocker: missing credentials or permissions, a Bug path with no local repro loop, a required CI check still red after 2 fix attempts, an unresolvable merge conflict, or a human-only action (2FA, billing, external account provisioning, or unasked destructive action).

Merge only when required checks pass, spec gaps are closed, the branch holds only this PR's commits, and documented standards violations are resolved. When blocked, update the record, present unmerged PRs with URL, base branch, size, change map, confidence, and risk, name the blocker, and end with one `Next step: <action>` line.
