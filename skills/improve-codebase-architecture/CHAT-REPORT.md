# Chat report format

Specification for the owner report `improve-codebase-architecture` renders directly in chat. Deliver it as plain Markdown with compact tables and Mermaid diagrams. Never write an HTML or Markdown report file; write only the JSON candidate index to the OS temp directory.

Reuse the in-session formatting rules from [catch-up](../catch-up/SKILL.md) and [decisions](../decisions/SKILL.md). No custom UI blocks, question widgets, HTML, CSS, or external assets.

## Message rules

- Start with one bold line naming the repo, commit, and date, followed by the visible warning: **Do not use as source of truth.** Exploratory findings only; verify against current code before acting.
- Use bold labels and single blank lines between sections. Never use Markdown headings, `---` rules, blockquotes, or emoji bullets. Mobile renderers add tall gaps above headings and rules.
- Render the six sections in this order: Coverage (including test inventory summary), State machines, Invariants, Test suite, Deepening candidates, Full recommended sequence.
- Put plain English first and keep paths, `file:line` evidence, and symbol names inside candidate blocks. Never start a line with `#123`.
- Keep table cells short so tables read on a phone; add no columns beyond the fixed audit columns. Use a Mermaid diagram when it beats prose, not for decoration.
- Keep Mermaid small: 12 nodes max, short labels, quoted edge labels in pipe form (`-->|"label"|`, `-.->|"leak"|`) so periods do not break parsing.
- Never put exact implementation code in the plan; specs own implementation detail.

## Vocabulary and specificity

Use only `module`, `interface`, `implementation`, `depth`, `deep`, `shallow`, `seam`, `adapter`, `leverage`, `locality` (plus model terms `state`, `state machine`, `lifecycle`, `transition`, `invariant` and test terms `test suite`, `test sweep`, `algorithmic logic`, `boundary IO`, `integration flow`). Never substitute `component`, `service`, `unit`, `API`, or `boundary`.

Name the actual module and structural gain in every sentence (`locality: bugs concentrate in OrderIntake`, never "easier to maintain"). Delete any sentence that would survive find-and-replace on the repo name.

## Coverage

Completeness table:

| Area | Lifecycles audited | Invariants audited | Not audited | Why |
| --- | --- | --- | --- | --- |

Follow with the test inventory summary from [TEST-POLICY.md](TEST-POLICY.md): category, count, files, keep or delete, replacements, and non-functional checks noted out of scope.

## State machines

One compact block per lifecycle:

- Bold title, strength (`strong`, `worth exploring`, or `speculative`), and `implicit` or `partly explicit`.
- Compact transition table for decision-bearing transitions, with `file:line` evidence.
- Two short before/after Mermaid `stateDiagram-v2` diagrams (dashed edges for unknown or unenforced transitions).
- One-sentence Problem and Recommended form. Name the illegal states removed, illegal transitions rejected, and acceptance test category.
- One-line Interface change, the compact plan block, and Wins bullets (6 words max each).

## Invariants

Render one table using [MODEL-AUDIT.md](MODEL-AUDIT.md) columns plus `Rank` (`impact / confidence / effort / risk`). Mark `none` under Current enforcement in bold. Group by family only when more than 8 rows exist, omitting empty families. Put each invariant's plan block below the table.

## Test suite

If there are no deletions, write one line: `No tests outside the policy.`

Otherwise render one test sweep block: bold title, evidence, before/after counts (`120 -> 40`), one-sentence Problem and Solution, plan block with deletions grouped by module and replacements, and short Wins bullets.

## Deepening candidates

One block per candidate:

- Bold title with strength and dependency category (`in-process`, `local-substitutable`, `ports & adapters`, `mock`).
- `file:line` evidence.
- Two short before/after Mermaid diagrams (or one diagram with the broken step marked `✗`). Zero explanatory paragraphs: if a diagram needs a paragraph, redraw it.
- One-sentence Problem and Solution, one-line Interface change, one-line Deletion test, compact plan block, and Wins bullets (6 words max each).

## Plan block

Under each finding, render the action fields from the [candidate format](MODEL-AUDIT.md#candidate-format) as a compact block:

- **Files**: `path/a.ts`, `path/b.ts`
- **Steps**: seam-level steps; no implementation code
- **Tests deleted**: grouped by module with replacements, or `none`
- **Acceptance test**: `<category>: <test file>: <case>`, or `zero out-of-policy tests` for a test sweep
- **Unslop check**: `emil-unslop-code` clean on diff
- **Blocked by**: candidate IDs or `none`
- **Rank**: `impact / confidence / effort / risk (<why>)`

## Diagram patterns

Use Mermaid fenced blocks only. Never hand-build boxes, inline SVG, cross-sections, or HTML/CSS diagrams; use subgraphs, node shapes, or a compact table instead.

- **`flowchart LR` / `sequenceDiagram`**: tangled call chains, dependency order, or multi-hop round trips. Quote edge labels in pipe form (`-->|"label"|`, `-.->|"leak"|`) so periods do not break parsing.
- **`stateDiagram-v2`**: lifecycles before and after; dashed edges for unknown or unenforced transitions.
- **Styling**: use Mermaid `classDef` for red leakage and dark deep modules. Put the meaning in the edge label or node text too so color never carries it alone.
- **Structure**: use subgraphs and short node labels for module boundaries and call-tree collapse. Replace cross-sections or mass diagrams with a compact table when a diagram would exceed 12 nodes.
- **Size**: 12 nodes max, short labels, phone-readable. Split into before/after diagrams rather than one crowded chart.

## Full recommended sequence

Include every surviving candidate in the recommended plan. Never cap the recommendation at the first few candidates or leave lower-ranked findings as an unordered menu. Ranking sets execution order, not whether a candidate is recommended.

Open with a compact ordered list or Mermaid dependency chain in execution order. Name the first unblocked candidate as the starting point and keep every blocked candidate behind its blockers. Then give a before/after interface sketch for the sequence's first step: entry points, invariants, ordering, error modes, and internals hidden behind the seam. Each candidate keeps its full plan block in its section above; this section adds only the execution order and the first-step interface sketch.
