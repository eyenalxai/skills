# Chat report format

Specification for the owner report `improve-codebase-architecture` renders in chat as plain Markdown with compact tables and Mermaid diagrams. Write only the JSON candidate index to the OS temp directory.

Follow the plain-Markdown rules in [catch-up](../catch-up/SKILL.md) and [decisions](../decisions/SKILL.md).

## Message rules

- Open with one bold line naming the repo, commit, and date, followed by the warning: **Do not use as source of truth.** Exploratory findings only; verify against current code before acting.
- Separate sections with bold labels and single blank lines rather than Markdown headings or `---` rules, which add tall gaps on mobile.
- Render the six sections in order: Coverage (including the test inventory summary), State machines, Invariants, Test suite, Deepening candidates, and Full recommended sequence.
- Lead with plain English and keep paths, `file:line` evidence, and symbol names inside candidate blocks.
- Keep table cells short for phone readability and stick to the fixed audit columns.
- Keep plans at seam level; specs own implementation code.

## Vocabulary and specificity

Use the exact terms from `codebase-design` (`module`, `interface`, `implementation`, `depth`, `deep`, `shallow`, `seam`, `adapter`, `leverage`, `locality`), model terms (`state`, `state machine`, `lifecycle`, `transition`, `invariant`), and test terms (`test suite`, `test sweep`, `algorithmic logic`, `boundary IO`, `integration flow`). Never substitute `component`, `service`, `unit`, `API`, or `boundary`.

Name the actual module and structural gain in every sentence (`locality: bugs concentrate in OrderIntake`). Delete any sentence that would survive find-and-replace on the repo name.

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
- One-sentence Problem and Recommended form naming the illegal states removed, illegal transitions rejected, and acceptance test category.
- One-line Interface change, the plan block, and Wins bullets (6 words max each).

## Invariants

Render one table using the [MODEL-AUDIT.md](MODEL-AUDIT.md) columns plus `Rank` (`impact / confidence / effort / risk`). Bold `none` under Current enforcement. Group by family only when more than 8 rows exist, omitting empty families. Place each invariant's plan block below the table.

## Test suite

If there are no deletions, write one line: `No tests outside the policy.`

Otherwise render one test sweep block: bold title, evidence, before/after counts (`120 -> 40`), one-sentence Problem and Solution, plan block with deletions grouped by module and replacements, and short Wins bullets.

## Deepening candidates

One block per candidate:

- Bold title with strength and dependency category (`in-process`, `local-substitutable`, `ports & adapters`, `mock`).
- `file:line` evidence.
- Two short before/after Mermaid diagrams (or one diagram with the broken step marked `✗`). If a diagram needs an explanatory paragraph, redraw it.
- One-sentence Problem and Solution, one-line Interface change, one-line Deletion test, plan block, and Wins bullets (6 words max each).

## Plan block

Under each finding, render the action fields from the [candidate format](MODEL-AUDIT.md#candidate-format):

- **Files**: `path/a.ts`, `path/b.ts`
- **Steps**: seam-level steps
- **Tests deleted**: grouped by module with replacements, or `none`
- **Acceptance test**: `<category>: <test file>: <case>`, or `zero out-of-policy tests` for a test sweep
- **Unslop check**: `emil-unslop-code` clean on diff
- **Blocked by**: candidate IDs or `none`
- **Rank**: `impact / confidence / effort / risk (<why>)`

## Diagram patterns

Write all diagrams as fenced Mermaid blocks, used only when a diagram communicates faster than prose.

- **`flowchart LR` / `sequenceDiagram`**: tangled call chains, dependency order, or multi-hop round trips. Quote edge labels in pipe form (`-->|"label"|`, `-.->|"leak"|`) so periods do not break parsing.
- **`stateDiagram-v2`**: lifecycles before and after; dashed edges for unknown or unenforced transitions.
- **Styling**: use Mermaid `classDef` for red leakage and dark deep modules, and repeat the meaning in the edge label or node text so color stays redundant.
- **Structure**: use subgraphs for module boundaries and call-tree collapse. Switch to a compact table whenever a diagram would exceed 12 nodes.
- **Size**: 12 nodes max, short labels, phone-readable. Split into before/after diagrams rather than one crowded chart.

## Full recommended sequence

Include every surviving candidate in the recommended plan. Ranking sets execution order so every valid finding has an ordered slot.

Open with an ordered list or Mermaid dependency chain in execution order, naming the first unblocked candidate as the starting point and placing every blocked candidate behind its blockers. Follow with a before/after interface sketch for the first step: entry points, invariants, ordering, error modes, and internals hidden behind the seam. Each candidate keeps its full plan block in its section above.
