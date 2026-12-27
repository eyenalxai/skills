---
name: decisions
description: One-decision-per-message calls. Walk open decisions strictly one per message in plain Markdown with a recommended pick. Use when a choice needs a clear title, visual, hinge, and reversibility before the owner answers.
---

# Decisions

Walk the user through open decisions **strictly one per message** so they build the mental model fast and decide in their own words (often by voice, at a desk or on a phone).

For a status summary before making calls, use status summary. When the decision is about a fresh pull request, PR stack, or branch to review or merge, use PR walkthrough first to cover a clickable link, how big it is, which areas it touches, a small call-path diagram, and confidence and risk (include only specific evidence such as a video or benchmark when it exists).

## The loop

1. **Order simplest to biggest** (or most time-sensitive first).
2. **Send one decision per message.** Keep each turn to one call so the user answers in their own words.
3. **Act on the answer right away.** Confirm what you did in one short line, then move to the next open decision.
4. **Ask each decision once.** Track settled decisions and present choices as plain Markdown prose.

## The shape

Every decision message follows the same comprehension-first structure:

1. **Spacious three-line opener** (generous blank lines between each so it breathes on desktop and phone):
   - Line 1: `*Decision N of M*` (use when two or more open decisions exist).
   - Line 2: `**<Plain-English title>**`
   - Line 3: `*My pick: **<Choice>***`
2. **Normal connected sentences with generous spacing.** Write short paragraphs separated by blank lines, the way a smart teammate explains a call out loud, using plain labels in place of robotic `Today:` / `Proposed:` / `Risk:` form fields.
3. **Show the real thing whenever seeing beats reading.** Drop in a concrete example of the user's actual problem (instead of an abstract spec), a Mermaid diagram showing the flow or all options, a compact 2 or 3 column comparison table, a type or interface shape, a call graph, or an image or before-and-after link. Keep prose and visual complementary. Let the diagram or table carry the detail while the text adds context.
4. **Name the hinge and reversibility naturally.** State the single tipping point that flips the choice (*"Only pick B if you need X"*) and whether the call is easily reversible (two-way) or hard to undo (one-way).
5. **End naturally.** Ask a short plain question, or just stop when the choice is obvious, using plain English in place of robotic `Say **"1"** or **"2"**` trigger boilerplate.

### Example: multi-option technical choice

````markdown
*Decision 1 of 2*

**Key remapper config**

*My pick: **Flat rules***

We want the launcher to replace your three remapping rules without turning into a huge JSON file. The only real difference between the two shapes is whether rules live in one flat list or inside named layers.

```toml
# Flat rules (my pick)
tap_hold = { key = "caps_lock", tap = "esc", hold = "lctrl" }
swap     = { device = "Split keyboard", from = "lctrl", to = "lcmd" }
block    = "cmd+f1"

# Layered keymap
[layers.base]
caps_lock = { tap = "esc", hold = "lctrl" }
"cmd+f1"  = "none"
[devices."Split keyboard"]
lctrl = "lcmd"
```

Flat rules read like English and cover 100% of your setup today, and we can add layers later without breaking anything. Only go with layers if you want firmware-style sub-layers right away.

Good to go with flat rules?
````

### Example: single-call decision with a diagram

````markdown
*Decision 2 of 2*

**Ship the memory watchdog in dry-run mode first?**

*My pick: **Dry-run for 48h***

Last night two Python jobs inside an agent session spiked to 46 GB and froze the workstation. The design is a small watchdog that tracks memory by process subtree and only watches processes spawned inside an agent's shell, so it can never touch the agent server itself.

```mermaid
flowchart LR
  A[agent shell] --> B[agent subtree]
  B -->|footprint > cap| C{mode}
  C -->|dry-run| D[log only]
  C -->|live| E[SIGTERM then SIGKILL]
```

Running dry-run first lets us confirm it catches real spikes without false positives, and it will not stop anything until you turn live mode on.

Should we start with dry-run, go straight to live, or leave it parked?
````

## Desktop + phone Markdown rules

- **Plain Markdown.** Use standard Markdown that renders anywhere, and express choices as prose (custom UI blocks rarely render on a phone).
- **Bold lines and single blank lines for breathing room.** Keep structural headings at `##` or as bold text, since `###` headings and `---` rules add tall gaps on mobile.
- **Compact tables and Mermaid diagrams are welcome** whenever a 2 or 3 column comparison or flow diagram lands faster than prose (keep table cells short so they stay readable on a phone).
- **Plain prose, verbatim quotes, and clean punctuation.** Reserve `>` blockquotes for verbatim quotes from a person, use plain bullet points in place of emoji bullets, and use periods or commas in place of em dashes.
- **Start lines with plain text or `PR`.** Write `PR #123` so a leading `#` stays plain text rather than becoming a top-level heading, and wrap inline code in a single pair of backticks.
- **Plain English everywhere.** Translate PR numbers, commit hashes, flags, and internal symbol names into what changes for the user, so they can answer cold from this message alone.
