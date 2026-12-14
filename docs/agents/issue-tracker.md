# Issue tracker: Linear

Issues and specs for this repository live in Linear, team **SKILL** (`Skills`)
in the **personal** workspace. Use the `rata` CLI for all operations.

## Repository link

The repository config lives in rata's local database, not in a committed file.
On a fresh machine, bind it once from the repository root:

```sh
rata link --workspace personal --team SKILL
```

The link is per clone, so every worktree of this repository shares it. When
`LINEAR_API_KEY` is set, rata uses that key and keeps the recorded workspace.

## Conventions

- **Neutral language**: never reproduce the user's words, mention the user, or
  name who decided in an issue, a comment, or a PR. State the decision in
  neutral, general language. Why: a quote or a name turns one message into
  durable text the next session can read as authority.
- **Current state only**: no prior attempts, prior sessions, prior issues,
  or earlier versions in the record. Why: history invites the next
  session to reopen a settled decision.
- **Create**: `rata issue create --title "..." --body-file - --assignee me`.
- **Read**: `rata issue show <ref> --comments --json`.
- **List**: `rata issue list --team SKILL` with the filters you need: `--state`,
  `--state-type`, `--label`, `--assignee`, `--parent`, `--text`, `--limit`.
- **Comment**: `rata issue comment create <ref> --body-file -`.
- **Apply / remove labels**: `rata issue label add <ref> <label...>` and
  `rata issue label remove <ref> <label...>`.
- **Close**: `rata issue close <ref> --comment "..."`.
- **Search**: `rata search "..."`.
- **Set a priority**: `rata issue update <ref> --priority <value>`.
- **Assign**: `rata issue assign --assignee me <ref>`. Create issues with `--assignee me`.

An issue reference accepts an identifier (`SKILL-42`), a UUID, or a
`linear.app` issue URL. List commands return one page; continue with
`--after <pageInfo.endCursor>` while `pageInfo.hasNextPage` is true.

## Pull requests

Issues describe the work; PRs deliver it. Linear's GitHub integration links a PR
to its issue from the branch name, the PR title, or the PR body, and moves the
issue by the magic word used:

- **Branch**: `feat/SKILL-42-short-slug`. The issue ID in the branch name links
  the PR automatically.
- **Title**: `<type>(<scope>): <summary>`.
- **Body**: `Closes SKILL-42` for a PR that completes the issue. Use
  `Refs SKILL-42` or `Part of SKILL-42` when the issue stays open.
- **One issue per PR.** When a PR really spans issues, name each one after
  `Closes`.

Closing magic words: `close`, `closes`, `closed`, `closing`, `fix`, `fixes`,
`fixed`, `fixing`, `resolve`, `resolves`, `resolved`, `resolving`, `complete`,
`completes`, `completed`, `completing`, `implement`, `implements`,
`implemented`, `implementing`, `linear issue`. Non-closing: `ref`, `refs`,
`references`, `part of`, `contributes to`, `toward`, `towards`. Relation only:
`relates to`, `related to`.

## GitHub integration

The Linear GitHub app must have access to `eyenalxai/skills`. Status automation
is a team setting: **Settings → Teams → SKILL → Workflows & automations → Pull
request and commit automations**. The intended mapping:

| PR event              | Issue state   |
| --------------------- | ------------- |
| opened or reopened    | `In Progress` |
| merged (closing word) | `Done`        |

A non-closing word still moves the issue on other events but skips the merge
destination. A relation word links the PR without changing status.

Repository autolinks are not configured. Linear URLs still work directly. Add a
GitHub autolink for `SKILL-` if you want bare identifiers to render as links.

Linear connects one GitHub account to one Linear workspace. The SKILL team
lives in the personal workspace; if the GitHub app is already bound to another
workspace, the integration cannot be enabled here.

A T3 Code thread registers every PR it creates or picks up with
`link_pull_request` and the full PR URL. For a stack, register every layer. A
delegated child returns the PR URL, head SHA, and check state to its parent.

## When a skill says "publish to the issue tracker"

Create a Linear issue with `rata issue create`, set its priority, and assign it
to the owner (`--assignee me`).

## When a skill says "fetch the relevant ticket"

Run `rata issue show <ref> --comments`.

## Priorities

Every issue carries a priority:

- `urgent`: breaks production or blocks a release.
- `high`: blocks other work.
- `medium`: the fallback when no other value applies.
- `low`: nice-to-have.
