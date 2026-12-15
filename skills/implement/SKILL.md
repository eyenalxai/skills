---
name: implement
description: "Implement one approved ticket or change with tdd, code-review, pr, and pr-brief. Canonical single-ticket worker contract."
disable-model-invocation: true
---

# Implement

Build one approved ticket or change and deliver one reviewable PR. A frontier of 2+ ready tickets routes to `implement-spec` so the crew chief owns the graph and stack. This file is also the canonical single-ticket worker contract used by `implement-spec` workers.

If the owner passes a ticket reference, load the `rata` skill with the Skill tool, fetch the ticket from Linear, and refer to it by title in replies (never by bare id). If the reference is ambiguous, ask. Load the `rata` skill before any later Linear operation too.

## 1. Check the gate before the first edit

Read the mission document and gate decisions.

```text
Is every authorizing gate approved (plus Fog decision gates if Fog)?
├── No  -> Stop and ask at the gate. Never make "just a small edit" or treat a draft/proposal as approval.
└── Yes
    ├── Does the edit stay inside the approved rule changes and file pattern?
    │   ├── No  -> Stop and reopen the gate. Never widen scope silently.
    │   └── Yes -> Proceed.
```

Never add an unapproved file, skill, script, or test harness. Unasked work looks like progress while bypassing the owner's decision.

## 2. Branch and stack base

One ticket, one PR.

- **No blockers:** branch from `main` (or the mission's named base commit).
- **One unmerged blocker:** branch from the blocker's branch and set that branch as the PR base, so the PR shows only this layer's diff.
- **Multiple blockers:** wait until all but one merge, then stack on the last.

## 3. Build and verify

- **Seams and tests:** load `tdd` via the Skill tool when the work has a code seam, and test only at the seams approved in the spec, ticket, or gate. Prose or markdown changes have no code seam; skip `tdd`, never invent a test harness, and verify against the repo's writing standard instead.
- **Domain and design skills:** load `api-design` when designing or changing module or API interfaces; load `effect` when editing Effect v4 TypeScript code.
- **Cleanup when warranted:** after tests pass, load `simplify` if the change introduced redundant wrappers, duplicate state, or unnecessary indirection. Skip it on small, already-clean edits.
- **Repo commands:** run the build and check commands the repo documents. If none exist, say so in the PR; never invent one.
- **New decisions:** if building reveals a missing decision, stop and walk it with the owner using `decisions` instead of guessing.
- **Review and PR:** once built, load `code-review` and fix the findings (routing structural cleanup findings to `simplify`), then load `pr` to shape the PR body. Commit to the current branch and open one GitHub PR against its stack base (with `Closes <ticket>`).

## 4. Handback

Load `pr-brief` to present the PR in chat (clickable URL, size bar, Mermaid change map, confidence, and risk). Put the verdict first in plain words (no status block, no bare tracking keys). Keep head SHAs in the PR. The owner reviews and merges bottom-up.

When the owner challenges a finding, a recommendation, or a fact, load `pushback` before you reply.
