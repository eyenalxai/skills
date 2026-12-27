---
name: tdd
description: "Test-first development. Run vertical red-green slices at approved seams. Use when building code with an approved test seam."
---

# Test-driven development

Strict red-to-green loop. Consult this before and during every cycle because checking test quality after the code is written is too late to correct a wrong seam or tautological assertion.

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## When to run

```text
Does this change have an approved code seam (spec Testing Decisions, ticket criteria, or gate)?
├── Absent (prose/markdown only) -> Verify against the repo's writing standard.
├── Missing or ambiguous     -> Stop and ask or surface the missing seam at the gate; build tests only at a real architectural seam.
└── Yes                      -> Run the red-green loop at that seam.
```
Match test names to codebase concepts. `tests.md` and `mocking.md` beside this file hold examples and mocking rules. If the seam's interface shape is unclear, apply the API and module boundary design capability and use the deep-module design capability for seam and depth terms.

## What makes a test worth keeping

Tests exercise **public behavior through the approved seam**, asserting only on observable behavior. After refactoring internals while behavior stays unchanged, every test must still pass untouched. Reject these anti-patterns on sight: **implementation-coupled** (mocks internal collaborators, calls private methods, or asserts on side channels such as querying a DB directly), **tautological** (recomputes the expected result with the same formula as the code, like `expect(add(a, b)).toBe(a + b)` or hand-mirrored snapshots, instead of using fixed literals, worked examples, or the spec for expected values), and **horizontal slicing** (writing all tests first, then all code, which tests imagined shapes and locks in structure before the problem is understood).

## The loop

Work in **vertical slices**, one behavior at a time. **Red:** write one failing test at the approved seam for the next slice and confirm it fails for the right reason (a test that passes immediately proves nothing). **Green:** write the smallest implementation that makes the current test pass, and add code only for that behavior because anticipating later tests or adding speculative abstractions locks in unproven structure. **Repeat** until every acceptance criterion is green. **Leave refactoring for review:** route structural cleanup to behavior-preserving simplification and two-axis code review in a separate pass because mixing behavior and structure hides which one broke a test.
