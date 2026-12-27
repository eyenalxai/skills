---
name: to-questionnaire
description: "Discovery questionnaire. Turn a decision the owner cannot answer alone into a crisp questionnaire for one recipient. Use when a decision needs facts from someone else."
---

# To questionnaire

Turn a decision the owner cannot make alone into a **questionnaire**, a Markdown file the owner sends to one person to fill out async, or walks through live.

**Grill the send.** Only ask the owner about who gets the document and what decisions depend on the answers. Use the questionnaire to discover the subject.

## Procedure

1. **Who is it going to?** Ask in one exchange for the recipient's role, expertise, and relationship to the owner. This sets the tone and how much background the document needs.
2. **What do you need back?** Ask in one exchange for the exact decisions or facts the owner needs from this person. Tie every question back to a decision.
3. **Write the file.** Save to `to-questionnaire-<slug>.md` in the current directory and report the path. Confirm every item from step 2 maps to at least one question.

## Document structure

Order questions most-important-first because async often gives you one shot. Group under `##` theme headings when there are more than five questions. Keep every question to one idea. Compound questions come back half-answered.

```markdown
# <Questionnaire title>

**Purpose:** why this exists and what decision rides on it.

**From:** <owner> | **To:** <recipient> | **How answers will be used:** <destination>

## Context

One short paragraph for a reader who is not in the owner's head. Enough to answer well, kept short of a full spec.

## How to answer

Deadline and estimated time. Note that partial answers and "I don't know" are useful. Flag uncertainty in place of skipping a question.

## <Theme heading>

### What peak traffic should launch support?

_Why this matters: decides whether to provision burst capacity now or defer it._

>

## Anything else?

Share anything else we should know?
```

Add `_Why this matters:_` only when a question could be misread or invite a throwaway answer.
