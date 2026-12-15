# Triage labels

The skills speak in terms of two category roles and six state roles. This file maps those roles to the label strings this repo's issue tracker uses. The canonical label is the stable role key the skills use; the tracker label is the human-facing name in the tracker.

## Category labels

| Canonical label | Label in our tracker | Color | Meaning |
| --- | --- | --- | --- |
| `bug` | `Bug` | `#EB5757` | Something is broken |
| `enhancement` | `Improvement` | `#4EA7FC` | New feature or improvement |

## State labels

| Canonical label | Label in our tracker | Color | Meaning |
| --- | --- | --- | --- |
| `needs-triage` | `Needs Triage` | `#F2C94C` | The owner needs to evaluate this issue |
| `needs-info` | `Needs Info` | `#F2994A` | Waiting on the reporter for more information |
| `ready-for-agent` | `Ready For Agent` | `#4CB782` | Fully specified, ready for an agent to run unattended |
| `ready-for-human` | `Ready For Human` | `#27AE60` | Requires the owner to implement |
| `wontfix` | `Cancelled` | `#828282` | Will not be addressed |
| `duplicate` | `Duplicated` | `#95A2B3` | Duplicate of an existing issue |

## Workspace labels outside triage

| Label | Color | Meaning |
| --- | --- | --- |
| `Feature` | `#BB87FC` | Larger feature work tracked alongside the triage categories |

When a skill names a role, use the corresponding label string from this table.

Edit the "Label in our tracker" and "Color" columns to match the vocabulary this repo uses. Keep related labels in one color family with distinct shades: Needs Triage and Needs Info in the warm family, Ready For Agent and Ready For Human in the green family, Cancelled and Duplicated in the neutral family. Why: a glance at the label tells the reader the role group before the exact state.
