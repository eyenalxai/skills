---
name: catch-up
description: "Status summary. Write a short plain-English status summary grouped by theme. Use when the owner asks where things stand, what is left, or for a catch-up."
---

# Catch-up

Use this whenever the user asks for status, open threads, or what changed while they were away. Your job is **3-second orientation in plain English**, the way a sharp teammate explains what is happening out loud. Keep internal engineering detail in reserve. Once the user wants to make calls on open items, switch to one-decision-per-message calls.

## Core rules
- **Theme-grouped.** If 4+ workers, PRs, or lanes are running, group them into **2-3 plain-English goals** with counts (`Speed (3)`, `In-process backend (2)`, `Fixes (3)`). Summarize by goal so the update stays short and scannable.
- **Plain-English detail by default.** Keep machine names (`box-07`), branch or ticket codes (`BACKEND-PR-A1-...`), commit hashes, model labels, heartbeat timers (`9s ago`), `file:line` paths, and internal symbol or function names in reserve, and share them only if the user asks to drill in.
- **Use at most one inline code token per bullet, preferring plain English.** Every backticked token slows down reading. Rewrite code-heavy bullets in plain English and wrap inline code in a single pair of backticks.
- **60-120 word budget.** Lead with one bold headline and a short italic window or count joined by `·`, highlight the single biggest win or blocker in 1-2 plain sentences, then at most 3-5 short bullets (one line each with flat parentheticals).
- **Checkboxes only for real tracking items.** Use `- [x]` / `- [ ]` for open threads, milestones, or items the user is tracking. For a healthy background fleet with nothing needing the user, plain bullets or a compact table read cleaner than 8 unchecked boxes.
- **Use compact tables and Mermaid diagrams when they beat prose.** Tables suit benchmarks, before/after metrics, or side-by-side status with 2-3 columns and short cells. Mermaid suits pipeline stages, dependency chains, or what unblocks what at a glance.
- **Deltas only.** Report what changed since the last check-in. Collapse unchanged items into one short italic line (*"4 other items unchanged"*).

## Bad vs. good (orchestrator / fleet update)
**Bad (internal ledger dump, unreadable):**

```markdown
### Live on the 8 active boxes right now (all ticking within the last 53 s)
- [ ] **box-07** (BACKEND-PR-A1-CC-TIMING, fast-model, 1s ago): finishing in-memory cc_ns on EmitResult + KEEP_STAGE=1 + system toolchain judge.
- [ ] **box-08** (BITSET-BUF-ASSUME, fast-model, 6s ago): fixing the BufGrow assume(cap >= target) handle-reload bug on bitset_and (1.53x reference).
```

**Good (3-second plain-English catch-up):**

```markdown
**Compiler fleet is flying** · *14 landed in 2h, nothing stuck*

String joining is now **2x faster than the reference** (cut 62% of runtime by copying whole words at once).

**In flight (8 builders across 3 tracks)**
- **Speed (3):** closing the last two benchmark gaps (string maps and bitset bounds).
- **In-process backend (2):** adding C function-pointer calls so the compiler can call the backend directly, plus timing the C compiler step.
- **Fixes (3):** readable parse errors in tests, a const method bug, and moving disk storage off raw libc.

Nothing needs you right now. Want to drill into any of those?
```

## Other shapes
**Multi-bucket open threads (at most 3 sections, 5 bullets per section):**

```markdown
**Open threads** · *Saturday night*

**Before Tuesday's flight**
- [ ] **Insurance renewal:** the enrollment window likely closes tomorrow.
- [ ] **Conference slides:** final slides and a 5-minute clip due Tuesday.

**Open from today**
- [x] **Status template:** tightened and synced.
- [ ] **Memory eval:** ready to race 30 tasks against the baseline plugin.

Want to walk through the open decisions one at a time, or jump straight to one?
```

**Compact table + Mermaid when numbers or dependencies are the story:**

````markdown
**Memory benchmark** · *30 coding tasks*

| Setup | Pass rate | Avg cost |
| --- | --- | --- |
| Plain folder | 63% | $0.42 |
| Frozen prefix + full-text search | 87% | $0.24 |
| Embeddings + reranker | 84% | $0.31 |

```mermaid
flowchart LR
  A[PR #154 CI] --> B[Tag v0.3.15]
  B --> C[Windows zip]
  B --> D[Mac installer + update feed]
  C & D --> E[Deploy site]
```
````

**All clear:**

```markdown
**All clear.** Nothing needs you. PR #9279 merged at 9:12 with zero errors, and the header rollout is finishing on its own.
```

## Desktop + phone Markdown rules
- **Plain Markdown only.** Use standard Markdown that renders anywhere, express choices as prose, keep headings as bold labels (mobile adds a tall gap above `###` and some desktop clients shrink them), and use single blank lines between sections in place of `---` rules.
- **Keep quotes and emphasis plain.** Reserve `>` blockquotes for verbatim quotes from a person, write questions as natural prose in place of robotic `Say "X"` trigger boilerplate, and use plain-text words in place of emojis.
- **Start lines with plain text or `PR`.** Write `PR #123`, because many mobile renderers read a leading `#` with no space as a top-level heading.
- **Use lists or blank lines for breaks.** Because a single newline collapses to a space in some clients and breaks the line in others, put each `Label: value` line in a list item with `- `.

## When there is more detail
Keep the chat catch-up short and disclose depth on demand. Expand just the topic the user asks about, or for a big research, audit, or multi-PR breakdown keep the short catch-up and include one link to a dark-mode page with full details.
