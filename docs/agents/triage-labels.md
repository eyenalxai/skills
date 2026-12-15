# Triage labels

The skills speak in terms of two category roles and six state roles. The canonical label is the stable role key the skills use; the tracker label is the human-facing name in Linear.

| Canonical label | Label in our tracker | Color | Meaning |
| --- | --- | --- | --- |
| `bug` | `Bug` | `#EB5757` | Something is broken |
| `enhancement` | `Improvement` | `#4EA7FC` | New feature or improvement |
| `feature` | `Feature` | `#BB87FC` | Larger feature work |
| `needs-triage` | `Needs Triage` | `#F2C94C` | The owner needs to evaluate this issue |
| `needs-info` | `Needs Info` | `#F2994A` | Waiting on the reporter for more information |
| `ready-for-agent` | `Ready For Agent` | `#4CB782` | Fully specified, ready for an agent to run unattended |
| `ready-for-human` | `Ready For Human` | `#27AE60` | Requires the owner to implement |
| `wontfix` | `Cancelled` | `#828282` | Will not be addressed |
| `duplicate` | `Duplicated` | `#95A2B3` | Duplicate of an existing issue |

`Bug`, `Improvement`, and `Feature` are workspace-level labels in Linear; use them directly instead of creating team copies. Triage assigns one of `Bug` or `Improvement` as the category and one state label. `Feature` is not assigned by triage.

A live, triaged issue carries exactly one category role and one state role. Related state labels share a color family with distinct shades: Needs Triage and Needs Info are warm, Ready For Agent and Ready For Human are green, Cancelled and Duplicated are neutral.
