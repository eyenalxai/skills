---
name: diagnosing-bugs
description: Reproduction diagnosis. Build a tight red-capable loop, minimize the repro, rank falsifiable hypotheses, instrument one variable at a time, and gate the regression fix. Use when something is broken, failing, slow, or reported as a bug.
---

# Diagnosing bugs

Build a tight, red-capable feedback loop before theorizing. Guessing from code before a repro is the failure this skill prevents. Skip a phase only for an explicit reason. If the problem is a claimed tool, API, or library limitation rather than broken behavior, verify the limit against pinned source before working around it.

## Protect main context

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## Redact every secret

Before showing any command, output, or artifact, replace secrets, credentials, and auth headers with `<REDACTED>`. Drive scripts from environment variables and quote only signal lines from captured traces. If redacted output is insufficient to diagnose, stop and ask the owner.

## Phase 1: build a tight feedback loop

**This phase decides the diagnosis.** Spend disproportionate effort here to build a fast, deterministic, red-capable command, trying these shapes in order:

1. Failing test at the bug's seam (unit, integration, or e2e).
2. Curl/HTTP script against a local dev server.
3. CLI invocation on a fixture diffed against expected stdout.
4. Headless browser script asserting on DOM, console, or network.
5. Replay of a captured trace/request/event log in isolation.
6. Minimal throwaway harness calling the buggy path directly.
7. Property/fuzz loop (1,000 random inputs) for intermittent wrong output.
8. Bisection script for `git bisect run` when a regression appeared between two known states.
9. Differential loop comparing old vs. new versions or two configs.
10. HITL bash script (`scripts/hitl-loop.template.sh`) only when a human must click.

**Tighten it.** Cache setup, assert on the exact reported symptom instead of a vague crash check, and pin time/RNG/filesystem/network. Target seconds instead of minutes. For flaky bugs, amplify until reproducible (loop 100x, add concurrency/stress, narrow timing windows). A 50% flake is debuggable, and a 1% flake needs amplification first.

**Cannot build a loop?** Stop. List what you tried and ask the owner for (a) repro environment access, (b) a redacted artifact (HAR, logs, core dump, timestamped video), or (c) permission for temporary production instrumentation. Theorize only once a loop exists.

**Exit check.** One command already executed at least once (redacted output shown) that is red-capable on the exact symptom, deterministic, fast, and runnable unattended. Proceed to Phase 2 only after a red-capable command passes this check.

## Phase 2: reproduce and minimize

Confirm the loop reproduces the **exact reported symptom** across runs, then shrink inputs, callers, config, and steps one at a time until removing any remaining element turns the loop green. A minimal repro shrinks the hypothesis space and becomes the regression test. Enter Phase 3 only after the bug is both reproduced and minimized.

## Phase 3: hypothesize

Generate **3 to 5 ranked, falsifiable hypotheses** before running probes (one hypothesis anchors on your first guess). Each must state a concrete prediction:

> "If `<cause>` is responsible, then `<change Y>` will eliminate the symptom or `<change Z>` will make it worse."

Keep only guesses that state a prediction. Show the ranked list to the owner so they can re-rank or rule items out with domain knowledge. Proceed with your ranking if the owner is away.

## Phase 4: instrument

Map each probe to a specific hypothesis and change **one variable at a time** so results stay unambiguous.

- **Tool order.** Debugger/REPL breakpoint first and targeted boundary logs second. Use targeted logs instead of logging everything and grepping.
- **Tag every debug log** with a unique prefix (`[DEBUG-a4f2]`) so cleanup is one grep.
- **Performance regressions.** Establish a baseline measurement before changing code (timing harness, profiler, or query plan) and bisect. Keep temporary debug logging out of the hot path because logging perturbs the measurement it tries to observe. Measure first, fix second.

## Phase 5: fix and regression test

**Gate check first.** Read the work record or conversation. A Bug path requires the **scope and understanding gate** (repro + fix direction) before editing production code. A diagnosis supplies evidence. Pending gate approval requires stopping and asking first.

Write the regression test **before** the fix at a correct seam (one that exercises the real call-site failure chain). Build tests only at real architectural seams. When a seam is missing, stop and surface the gap at the gate. If the gate approves proceeding despite the gap, document the missing seam as a finding.

When a seam exists, run these steps in order:

1. Turn the minimized repro into a failing test at that seam and watch it fail (if mutating code/fixtures to prove red, diff against pristine to confirm the mutation landed).
2. Apply the fix and watch it pass.
3. Re-run the Phase 1 loop against the original, unminimized scenario.

## Phase 6: cleanup checklist

Verify before declaring done:

- [ ] Original Phase 1 repro passes cleanly.
- [ ] Regression test passes (or missing seam is documented).
- [ ] Zero `[DEBUG-...]` logs remain (`grep` verified).
- [ ] Throwaway prototypes deleted or moved to a marked debug location.
- [ ] Winning hypothesis stated in the commit or PR body for future debuggers.
