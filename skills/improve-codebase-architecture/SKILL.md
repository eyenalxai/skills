---
name: improve-codebase-architecture
description: Architecture survey. Audit shallow modules, implicit state machines, unenforced invariants, and out-of-policy tests, then write a temp report and one-screen brief. Use when the owner asks for an architecture pass before a grill or refactor.
---

# Improve codebase architecture

> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.

Read-only planning pass with four jobs: deepen shallow modules and shrink interfaces, surface every implicit state machine, uncover every unenforced invariant, and prune the test suite to algorithmic logic, boundary IO, and integration flows. Write the full Markdown report and JSON candidate index to the OS temp directory, and send a one-screen brief in chat, collapsing into one combined brief when a mission is active in the session.

## Protect main context

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

Keep this pass strictly read-only on repository files. Implementation edits code and tests after the gate. Apply API and module boundary design first for the six design principles and disproof-based auditing, then use deep-module design terms: **module**, **interface**, **implementation**, **depth**, **seam**, **adapter**, **leverage**, **locality**. Mark pure deletion and simplification candidates for a behavior-preserving simplification pass.

## Process

### 1. Scope

Decide what is in and out before scanning. YAGNI: deepening pays off where code changes. Use the owner's direction when given. Otherwise inspect churn hot spots via `git log --name-only --oneline`. State and invariant passes claim completeness over their declared scope. When the repo exceeds one pass, declare audited packages and list skipped packages with reasons in the coverage table.

### 2. Model and scan

Read [MODEL-AUDIT.md](MODEL-AUDIT.md) and [TEST-POLICY.md](TEST-POLICY.md) first, then walk the fixed scan order (churn -> state -> invariants -> seams -> tests -> structural slop) and build four inventories with `file:line` evidence:

- **Lifecycles.** Every stateful entity (status fields, boolean clusters, phase timestamps, queues, sessions, subscriptions) with states, events, guards, side effects, persistence, and `unknown` edges.
- **Invariants.** Every assumed-but-unenforced rule across uniqueness, cardinality, ordering, tenancy, balances, temporal, referential, idempotency, concurrency, and immutability.
- **Abstractions and seams.** Missing, premature, or leaking abstractions, deletion-test verdicts, and dependency categories from deep-module design.
- **Test suite.** Every behavior test classified via [TEST-POLICY.md](TEST-POLICY.md) (`algorithmic logic`, `boundary IO`, `integration flow`, or `delete` with reason and replacement).

Keep only candidates backed by `file:line` evidence, a concrete failure mode, and for deepenings a passing deletion test. Record only observed states and invariants, marking undecided edges `unknown` and unenforced rules `none`. Bundle cross-module or standalone test deletions into one `test` sweep candidate sequenced first. Place single-module deletions inside that module's candidate steps.

### 3. Rank and sequence

Rank every surviving candidate on impact, confidence, effort, risk, and dependencies using the scales in [MODEL-AUDIT.md](MODEL-AUDIT.md). Put all surviving candidates into one executable sequence: blocking edges first, then impact -> effort -> risk. Recommend the full sequence so every valid finding has an explicit place in the plan.

### 4. Write the full plan and brief the owner

Resolve the OS temp directory (`$TMPDIR`, fallback `/tmp`, `%TEMP%` on Windows) and write two files:

- `<tmpdir>/architecture-review-<timestamp>.md`: the full owner report following [REPORT.md](REPORT.md#full-report-file), including the warning and all six sections in order.
- `<tmpdir>/architecture-review-<timestamp>.json`: the compact candidate index marked `"source_of_truth": false`:

```json
{
  "source_of_truth": false,
  "warning": "> **Do not use as source of truth.** Exploratory research findings only. Verify every claim against current code, pinned source, or primary documentation before relying on it.",
  "run": { "repo": "", "commit": "", "timestamp": "" },
  "coverage": [{ "area": "", "lifecycles": [], "invariants": [], "not_audited": [], "why": "" }],
  "sequence": ["deepening-01"],
  "candidates": [
    {
      "id": "deepening-01",
      "kind": "deepening",
      "title": "",
      "strength": "strong",
      "impact": "high",
      "confidence": "high",
      "effort": "M",
      "risk": "LOW",
      "evidence": ["path/file.ts:123"],
      "interface_change": "",
      "action": {
        "files": ["path/file.ts"],
        "steps": ["..."],
        "tests_deleted": ["path/test.ts"],
        "acceptance_test": "algorithmic logic: path/test.ts: sums the line items",
        "unslop_check": "rules are affirmative with reasons, punctuation uses periods and commas, no semicolons, dashes, or filler lines",
        "blocked_by": []
      }
    }
  ]
}
```

Field values: `kind` in `state | invariant | deepening | test`. `strength` in `strong | worth exploring | speculative`. `impact`/`confidence` in `high | med | low`. `effort` in `S | M | L`. `risk` in `LOW | MED | HIGH`. `sequence` lists every surviving candidate ID in execution order. Every non-sweep candidate's `acceptance_test` names one of the three test categories. A `test` sweep asserts zero remaining out-of-policy tests.

Send only the one-screen brief defined in [REPORT.md](REPORT.md#chat-brief) in chat, including both temp file paths and keeping plans at seam level (specs own full code interfaces).

### 5. Compose with mission or standalone

When a mission is active in this session, collapse the architecture brief, any evidence gathering takeaways, and the mission's first gate (or first decision call) into one combined one-screen brief in chat. Feed the report and JSON paths into requirements grilling and one-decision-per-message calls, and add them to the mission record's References table when the record is created after the gate. The record exists only after the gate, and References tracks load-bearing artifacts from that boundary.

Otherwise, send the standalone one-screen brief in chat, then run requirements grilling and one-decision-per-message calls on the full plan starting with its first unblocked candidate. Use deep-module design interface comparison when multiple credible interfaces or callers exist. After the gate approves the plan, route Change to implementation with a behavior-preserving simplification pass for pure deletion sweeps, and route Feature and Fog through spec drafting, ticket graph cutting, and implementation.
