# Issue tracker: GitLab

Issues and specs for this repo live as GitLab issues. Use the [`glab`](https://gitlab.com/gitlab-org/cli) CLI for all operations.

## Conventions

- **Create an issue**: `glab issue create --title "..." --description "..."`. Use a heredoc for multi-line descriptions. Pass `--description -` to open an editor.
- **Read an issue**: `glab issue view <number> --comments`. Use `-F json` for machine-readable output.
- **List issues**: `glab issue list -O json` with `--label` filters.
- **Comment on an issue**: `glab issue note <number> --message "..."`. GitLab calls comments "notes".
- **Apply and remove labels**: `glab issue update <number> --label "..."` and `--unlabel "..."`. Separate multiple labels with commas or repeat the flag.
- **Close**: `glab issue close <number>`. `glab issue close` does not accept a closing comment, so post the explanation first with `glab issue note <number> --message "..."`, then close.
- **Merge requests**: GitLab calls PRs "merge requests". Use `glab mr create`, `glab mr view`, `glab mr note`, and the rest with the same shape as `gh pr ...`, using `mr` in place of `pr` and `note` or `--message` in place of `comment` or `--body`.

Infer the repo from `git remote -v`; `glab` does this automatically inside a clone.

## Merge requests

Use the `glab mr` equivalents:

- **Read an MR**: `glab mr view <number> --comments`, and `glab mr diff <number>` for the diff.
- **Comment, label, and close**: `glab mr note`, `glab mr update --label` or `--unlabel`, `glab mr close`.

GitLab numbers issues and MRs separately, so `#42` is unambiguous once you know which surface the owner means.

## When a skill says "publish to the issue tracker"

Create a GitLab issue.

## When a skill says "fetch the relevant ticket"

Run `glab issue view <number> --comments`.
