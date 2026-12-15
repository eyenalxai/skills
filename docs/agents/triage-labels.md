# Triage labels

The skills speak in terms of three category roles and six state roles. This file maps those roles to the label strings used in Linear. The canonical label is the stable role key; the tracker label is the name shown in Linear.

| Canonical label | Label in our tracker | Color | Meaning |
| --- | --- | --- | --- |
| `bug` | `Bug` | `#EB5757` | Something is broken |
| `enhancement` | `Improvement` | `#4EA7FC` | Existing behavior or capability can be better |
| `feature` | `Feature` | `#BB87FC` | New capability that does not exist yet |
| `needs-triage` | `Needs Triage` | `#F2C94C` | Needs evaluation |
| `needs-info` | `Needs Info` | `#F2994A` | Waiting on the reporter for more information |
| `ready-for-agent` | `Ready For Agent` | `#4CB782` | Fully specified; an agent can run it unattended |
| `ready-for-human` | `Ready For Human` | `#27AE60` | Requires the owner to implement or decide |
| `wontfix` | `Cancelled` | `#828282` | Closed; will not be addressed |
| `duplicate` | `Duplicated` | `#95A2B3` | Closed; duplicate of an existing item |

`Bug`, `Improvement`, and `Feature` are workspace-level labels in Linear; use them directly instead of creating team copies.

Every triaged item carries one category label and one state label. Flow: `Needs Triage` -> `Needs Info`, `Ready For Agent`, `Ready For Human`, `Cancelled`, or `Duplicated`. A reporter reply moves `Needs Info` back to `Needs Triage`. Related state labels share a color family with distinct shades: Needs Triage and Needs Info are warm, Ready For Agent and Ready For Human are green, Cancelled and Duplicated are neutral.

## Wayfinder labels

Used by `wayfinder`. These are team-level labels in Linear and share a violet-to-pink family.

| Label | Color | Meaning |
| --- | --- | --- |
| `Wayfinder Map` | `#5B21B6` | The map issue holding the destination and decisions |
| `Wayfinder Research` | `#7C3AED` | Investigation ticket |
| `Wayfinder Prototype` | `#A855F7` | Prototype ticket |
| `Wayfinder Grilling` | `#C026D3` | Grilling decision ticket |
| `Wayfinder Task` | `#DB2777` | Manual prerequisite ticket |
