---
name: handoff
description: Session handoff. Compact the current conversation into a handoff document and self-contained next-session prompt that reports gates without granting them. Use when work must move to a fresh session, directory, harness, or owner-requested fresh context.
---

# Handoff

Package the current state so a fresh session resumes from current state and treats settled work as settled.

## When to hand off

Hand off only when the work travels or the current context cannot carry it: a side task needs isolation, the next step moves to another directory or harness, the owner asks, or prompt context reaches the gate. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. Keep a normal phase change in the same session. Use parallel build workers for parallel tickets instead of forcing a copied prompt and a fresh gate confirmation.

Two modes:

- **Inside an active mission:** prepend the sentence `Continue the work item issue from the tracker record.` to the generated chat prompt.
- **Standalone:** start the prompt directly with the work item line.

## Outputs

1. **Scratch handoff doc**: save to the OS temp directory (`$TMPDIR`, fallback `/tmp`, `%TEMP%` on Windows), outside the repo. Treat it as session transport and treat the prompt as the deliverable. Reference specs, issues, commits, and diffs by path or URL so nothing drifts. Redact secrets, tokens, and PII. Include a `Suggested capabilities` section listing the capability labels to load in order.
2. **Next-session prompt (the deliverable)**: end the chat reply with one fenced `text` block ready to copy. This is the only copy of the prompt. Deliver the prompt in chat only and keep it out of issues, PRs, commits, repo files, and durable work records because durable text gets mistaken for owner authority by later sessions.

If the owner passed arguments, focus the handoff on that next-session goal. Inside an active mission, use a short plain-English status summary for any orientation prose above the prompt block and follow the active phase's output contract. Standalone, keep orientation prose short and state that the work is standalone.

## Gate integrity

A handoff prompt **reports** a gate. The owner's words in the new session **grant** it. The agent writes the prompt, and treating a prompt as approval lets the agent approve its own work.

- If a gate is pending: write `Open gate: pending` and name the decision.
- If a gate was approved earlier: write `Open gate: approved, confirm it still holds` and name the decision. The next session presents it and waits for the owner's words.
- If a gate does not apply to the scope: write `Open gate: not used`.

Name the decision, state the gate status in neutral, general language, and refer to decisions impersonally so quotes and decider names stay out of the prompt. Treat scope approval as open until the owner states it in the new session. Have the next session present the decision.

## What the prompt must carry

- Work item issue title and team, with its tracking key and URL kept in the tracker. Before the first gate, write `Record creation waits for the gate` plus the requirements grilling ledger and open questions.
- Goal, why the next step is next, and what it unlocks.
- Scope, settled decisions, rejected options marked `Exclude from future proposals` with reason, and session plan.
- Base commit, open PRs in bottom-up merge order (with each PR's base branch when stacked), next frontier in plain words, and remaining blocking edges. A dependent ticket can stack once its blocker's branch exposes the needed interface. A ticket with multiple blockers waits until all but one merge, then stacks on the last.
- Current gate, how it was reached, and its status (`pending`, `approved, confirm it still holds`, or `not used`).
- Approved rule changes and file scope (a file list for small changes, a pattern plus exceptions for large ones).
- Top references for the next phase by path or URL, marking broken ones `stale: <what changed>`.
- Ordered capability labels to load from the next session's available skills list, plus the stop rule: if a listed capability has no matching skill in the available skills list, stop and name it instead of simulating it.
- Exact build and check commands.
- Output contract and handback: answer first, omit status headers because the decision comes first, and end with one plain `Next step:` sentence when the owner must act. Review each branch with two-axis code review against its base branch before opening the PR, open one PR per ticket or layer (stacked when dependent), shape each body with PR body shaping, and present with PR walkthrough (bottom-up for stacks, keeping head SHAs in the PR).

## What the prompt must exclude

- Leave out history of any kind (prior attempts, prior sessions, prior issues, or earlier versions) because it invites the next session to reopen settled work.
- Label any unapproved constraint `proposed`.
- State decisions in neutral, general language. Keep conversation quotes and names of deciders out of the prompt.
- Keep tracking keys and head SHAs in the tracker and PR so the prose stays clean.

## Starting shape

```text
Find the work item issue in Linear by its title: <title>. Use the `rata` CLI and operations in `docs/agents/issue-tracker.md`.
Goal: <goal>.
Current gate: <gate>, reached with <method>. Open gate: <pending | approved, confirm it still holds | not used>.
Rule changes: <list or pattern>. File scope: <list or pattern>. Out of scope: <what is out>.
Rejected options (listed under `Exclude from future proposals`): <option: reason>.
Open PRs (bottom-up merge order): <url -> base, or none>. Base commit: <sha>.
Next frontier: <plain name>: <why it is next and what it unlocks>. Tracking keys live in the work item record.
References for <phase>: <paths or URLs, with stale marks if broken>.
Load these capabilities in order from the next session's available skills list: <capability labels>. If a listed capability has no matching skill in the available skills list, stop and name it instead of simulating it.
Checks: <commands>. Run two-axis code review on each branch against its base branch before opening the PR, open one PR per ticket or layer (stacked when dependent), shape each body with PR body shaping, and present with PR walkthrough. Keep head SHAs in the PR. The owner reviews and merges, bottom-up for stacks.
```

*(Before the first gate, replace the first line with `Record creation waits for the gate.` and include the requirements grilling ledger and open questions.)*

## Audit before sending

Read the prompt as the next session will:

- [ ] Every gate claim awaits owner confirmation in the new session.
- [ ] Every rejected option carries a reason and is excluded from future proposals.
- [ ] Every unsourced constraint is labeled `proposed`.
- [ ] Every broken reference is marked `stale: <what changed>`.
- [ ] Large changes state rule plus file pattern.
- [ ] Chat prose uses neutral current-state language, with quotes, decider names, history, and head SHAs kept in the record or PR.
- [ ] Stacks state both stack order and bottom-up merge order.
