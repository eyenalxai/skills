<!--
Work item issue (mission document). Create or claim the record after the first gate.
Exception: on a Fog path, fog mapping creates the map before decision gates and
that map becomes the record. Add gate status and next step to the map body.

Rules:
- Neutral language: omit conversation quotes and decider names.
- Current state: omit history, prior attempts, prior sessions, and session logs.
- Snapshot: update at gates, session boundaries, scope changes, or error fixes.
-->

# <title>

Status: active
Scope: fog | feature | change | bug | trivial
Phase: classify
Goal: <one sentence>
Exit: PRs for review and merge

## Problem

<The failure or need in plain terms. Link the source. Omit history.>

## Flow

- [ ] requirements grilling: <rounds, source>
- [ ] fog mapping: <url>
- [ ] one-decision-per-message calls: <issue or url>
- [ ] spec drafting: <issue or url>
- [ ] ticket graph cutting: <urls>
- [ ] single-ticket implementation or parallel multi-ticket implementation <ticket or frontier>: <PR urls>
- [ ] two-axis code review <branch or stack>: <findings summary>
- [ ] merge <PR or stack>: <commit>

## Gates

Keep only the rows for this scope. Mark any excluded gate `not used` if shown because `skipped` is not a valid state. Status is `pending`, `approved`, or `not used`.

| Scope | Gate | Method | Document | Status | Date |
| --- | --- | --- | --- | --- | --- |
| Fog | Decisions | fog mapping | <map> | pending | |
| Fog | Scope and spec | requirements grilling and spec drafting | <spec> | pending | |
| Fog | Tickets | ticket graph cutting review | <tickets> | pending | |
| Fog | PR | two-axis code review and merge | <PR> | pending | |
| Feature | Scope and spec | requirements grilling and spec drafting | <spec> | pending | |
| Feature | Tickets | ticket graph cutting review | <tickets> | pending | |
| Feature | PR | two-axis code review and merge | <PR> | pending | |
| Change | Scope and understanding | requirements grilling | <issue> | pending | |
| Change | PR | two-axis code review and merge | <PR> | pending | |
| Bug | Scope and understanding | requirements grilling and reproduction diagnosis | <issue> | pending | |
| Bug | PR | two-axis code review and merge | <PR> | pending | |
| Trivial | Scope and understanding | short requirements grilling and issue | <issue> | pending | |
| Trivial | PR | two-axis code review and merge | <PR> | pending | |

## Session plan

| Session | Work | Exit |
| --- | --- | --- |
| 1 | Classify, run requirements grilling, draft the spec, and cut tickets (Feature/Fog), then present the gate | Gate decision |
| 2 | Run single-ticket or parallel multi-ticket implementation for the frontier (20-ticket frontier cap, batches of 5 to 16 workers, stacked by edge), and review each wave branch with two-axis code review before opening its PR | Stack PRs open for bottom-up merge |
| 3 | (Only if context cannot carry the next frontier) Run parallel multi-ticket implementation for the next unblocked frontier | Next stack PRs open |

Default frontier cap is 20 tickets with batches of 5 to 16 workers. Record any override in Decisions. For Change, Bug, or Trivial, session 1 ends at the scope and understanding gate and skips spec drafting and ticket graph cutting.

## References

| Reference | Why | Path or URL | Phase |
| --- | --- | --- | --- |

Verify entries at session start and mark broken entries `stale: <what changed>`.

## Decisions

Record settled decisions only because the requirements grilling ledger stays in chat until the gate.

- <decision>. Why: <reason>. Alternative: <rejected option, or "no alternative: <reason>">. Status: settled. Record: <issue>.

## Rejected options

- <option>: <reason>. Exclude this option from future proposals.

## Outputs

- spec: <issue or url>
- tickets: <urls>
- PRs: <urls, bottom-up merge order for stacks>

## Follow-ups

- <next mission or none: why>

## Next step

- Capability to load: <capability label>
- Gate: <gate>
- Method: <method>
- Why: <why this step is next>
- Unlocks: <what it makes possible>
- Command: <exact command>
- Produce: <output>
