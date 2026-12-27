# Issue tracker: Linear

Issues, specs, and tickets for this repo live in Linear. Pull requests live on GitHub.

Linear team: <team name>

## Tracker CLI

Use the `rata` CLI for every Linear operation. Run `rata status` first and fix auth or link errors before continuing. Read state names, labels, and the linked team from `rata status` instead of guessing.

- Read one or many issues: `rata issue <ref> <ref> ...`
- Create an issue: `rata issue create --title "<title>" --body-file - --priority <p> --assignee me --label <label>`
- Update fields or sections: `printf '%s' "$APPLY_JSON" | rata issue apply <ref> --file -`
- Claim and start: `rata issue start <ref>`
- Publish a spec and ticket graph: `printf '%s' "$GRAPH_JSON" | rata issue publish --file -`
- Add a blocking edge: `rata issue relate <ref> --blocked-by <blocker>`
- Comment: `printf '%s' "$TEXT" | rata issue comment <ref> --body-file - --dedupe-key <key>`
- Hand off with PR, state, sections, and one comment: `printf '%s' "$HANDOFF_JSON" | rata issue handoff <ref> --file -`
- Close with one comment: `printf '%s' "$TEXT" | rata issue close <ref> --comment-file -`

Run `rata <command> --help` for exact JSON shapes and flags. Read workflow state names and labels from `rata status`. Why: repository installs stay self-contained without requiring a separately installed skill.

## Conventions

- **One record per mission**: the work item issue is the mission document. Create or claim it after the first gate. A fog map is created when the fog path starts and becomes the record. Keep one record and omit a separate `Mission:` issue. Update the record at gates, handoffs, scope changes, or to fix a false record. Leave per-decision updates out. Why: a second issue duplicates the work, and per-decision updates bury the current state.
- **Neutral language**: write in neutral, general language. Omit the user's words, the user's identity, and decision-maker names from issues, comments, and PRs. Why: a quote or a name turns one message into durable text the next session can read as authority.
- **Current state only**: record current state only. Leave out prior attempts, prior sessions, prior issues, prior missions, and earlier versions. Why: history invites the next session to reopen a settled decision.
- **Specs and tickets**: a spec is a Linear issue. Its tickets are its child issues. Wire blocking edges between tickets. Add the `Ready For Agent` label to tickets by default and omit it only when instructed otherwise. Close a finished spec with a comment that points at the result.
- **Publishing and fetching**: when a workflow says publish to the issue tracker, create a Linear issue. When it says fetch the relevant ticket, read it from Linear. Use the `rata` CLI for both.
- **Labels**: use the exact names and colors in `docs/agents/triage-labels.md`. A map issue is one Linear issue labeled `Map`. Each child ticket carries one of `Research`, `Prototype`, `Grilling`, or `Task` and carries no other labels.
- **Fog mapping operations**: use native blocking edges for map children. Claim a ticket by assigning it before work starts. Resolve it with a comment, close it, and add a one-line context pointer to the map's Decisions so far.
- **Priorities**: urgent breaks production or blocks a release. High blocks other work. Medium is the fallback. Low is nice-to-have.

## Pull requests

Pull requests live on GitHub. Link each PR to its Linear issue from the branch name, PR title, or PR body, and close the issue with a closing word such as `Closes <issue-key>` when the PR completes it. Use `Refs <issue-key>` when the issue stays open. Keep one issue per PR. When a PR spans issues, name each one after `Closes`.

Use stacked PRs when work has dependent tickets or separable layers, such as an enabling refactor before a behavior change. Keep a cohesive edit as one PR targeting `main`. Base the bottom PR on `main` (or the mission's base commit) and each layer above on the branch beneath it so every PR shows only its own diff. Merge bottom-up. After each merge, retarget the next PR to `main`, rebase it onto `origin/main`, and rebase each layer above onto the updated branch beneath it. Keep each base branch until every PR stacked on it merges, because GitHub closes PRs whose base branch is deleted.
