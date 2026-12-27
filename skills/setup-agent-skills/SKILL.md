---
name: setup-agent-skills
description: "Configure a repo for Linear issue tracking, GitHub pull requests, and the triage label vocabulary before first use of the workflows."
disable-model-invocation: true
---

# Setup agent skills

Scaffold the per-repo configuration the workflows expect:

- **Issue tracker**: Linear for issues, specs, and tickets (`docs/agents/issue-tracker.md`).
- **Pull requests**: GitHub.
- **Triage labels**: category, state, and fog mapping label vocabulary (`docs/agents/triage-labels.md`, when the available skills list includes issue triage).

Issue tracking is Linear and pull requests are GitHub. Work prompt-driven. Explore first, confirm owner decisions, then write.

## Process

### 1. Explore

Inspect the repo directly, verifying every assumption:

- `git remote -v` and `.git/config` to confirm the PR remote is on GitHub.
- `AGENTS.md` at repo root, checking for an existing `## Agent skills` block.
- `docs/agents/`.
- Whether the `rata` CLI is installed and whether the available skills list includes issue triage and fog mapping capabilities (decides whether Linear access is ready and which label sections run).

### 2. Present findings and ask (one section at a time)

Summarize what exists and what is missing. Walk sections A and B sequentially (one answer before the next) so each choice stays clear. Lead every question with the recommended answer so the owner can accept in one word.

**Section A: GitHub remote and Linear access.**
- If `git remote -v` shows a missing GitHub remote, ask for the GitHub URL, run `git remote add origin <url>`, and confirm `gh repo view` succeeds before proceeding.
- If the `rata` CLI is not installed, stop and ask the owner to install it. Linear operations use the `rata` CLI directly.
- If the repo's Linear team is not recorded yet, ask which Linear team it uses.

**Section B: Triage labels.** Run this section only when the available skills list includes issue triage. When it applies, ask one question:
> Keep default labels (`Bug`, `Improvement`, `Feature`, `Needs Triage`, `Needs Info`, `Ready For Agent`, `Ready For Human`, `Cancelled`, `Duplicated`) and their colors? (recommended: **yes**)

Collect overrides only when the owner declines, so triage roles map to existing Linear labels rather than creating duplicates. Reuse stock Linear workspace labels that already cover a role, such as `Bug`, `Improvement`, and `Feature`, and record them in the mapping table. When the available skills list includes fog mapping, also keep its labels from the template (`Map`, `Research`, `Prototype`, `Grilling`, `Task`).

### 3. Confirm before writing

Show drafts of the `## Agent skills` block for `AGENTS.md` and each `docs/agents/*.md` file to create. Let the owner edit before writing.

### 4. Write

Update or create `AGENTS.md` (editing `## Agent skills` in place while keeping surrounding content):

```markdown
## Agent skills

### Issue tracker

Linear for issues and specs, and GitHub for pull requests. Use the `rata` CLI for Linear operations. See `docs/agents/issue-tracker.md`.

### Triage labels

<one-line summary>. See `docs/agents/triage-labels.md`.
```

Include `### Triage labels` and `docs/agents/triage-labels.md` only when Section B ran.

Write `docs/agents/*.md` from the templates in this folder:
- [issue-tracker-linear.md](./issue-tracker-linear.md) (fill `<team name>` with the Linear team)
- [triage-labels.md](./triage-labels.md)

When Section B ran, use the `rata` CLI to create any missing Linear labels with the colors from the template. Reuse labels already present in Linear instead of creating duplicates.

### 5. Finish

Confirm setup is complete, list the files written, and note that `docs/agents/*.md` can be edited directly later (re-run this setup only to reset or change repo conventions).
