---
name: codebase-design
description: "Deep-module design supplies shared vocabulary and seam strategy for deep modules. Use when designing module interfaces or deepening a module boundary."
---

# Codebase design

Shared vocabulary for **deep modules**: substantial behavior hidden behind a small interface, at a clean seam, tested through that interface. Use API and module boundary design first for its six design principles. Use this skill for deep-module terms, seam strategy, and parallel interface comparisons. Apply these terms to module interface and seam work because naming and style debates dilute them. Run an architecture survey to find candidates in a repo. Use `DEEPENING.md` for dependency-class deepening and `DESIGN-IT-TWICE.md` for parallel interface comparison.

Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.

## Vocabulary (use exact terms)

Use these exact terms in place of "component", "service", "unit", "API", or "boundary":

- **Module**: anything with an interface and an implementation (function, class, package, or vertical slice). Say "module" instead of unit, component, or service.
- **Interface**: everything a caller must know to use the module correctly: types, invariants, ordering rules, error modes, required config, and performance traits. Say "interface" instead of API or signature.
- **Implementation**: code hidden inside a module. **Adapter** differs: a Postgres repo can be a small adapter over a large implementation, while an in-memory fake can be a large adapter over a small one.
- **Depth**: leverage at the interface (behavior a caller or test exercises per unit of interface learned). Raw line-count ratio rewards padding. Deep means small interface, large hidden behavior. Shallow means interface nearly as complex as implementation.
- **Seam** (Michael Feathers): the place where behavior swaps without editing call sites, and where a module's interface lives. Say "seam" instead of boundary.
- **Leverage**: caller payoff from depth (one implementation serving N callers and M tests).
- **Locality**: maintainer payoff from depth (bugs, rules, and changes concentrate in one module, so fix once and stay fixed everywhere).

## Core principles

- **Depth belongs to the interface.** Measure depth by behavior callers reach through the interface rather than internal structure. A deep module can use small internal seams and helpers, and callers never see them.
- **Deletion test.** Delete the module mentally. If complexity disappears, it was a shallow pass-through, so collapse it. If complexity spills across N callers, it earns its keep.
- **Interface is the test surface.** Tests cross the same seam callers cross. Reaching inside turns internal refactors into broken tests.
- **Two adapters make a real seam.** One adapter is hypothetical. Add indirection only when something actually varies across the seam.

**Interface checklist for testability.** Inject dependencies instead of instantiating them inside (`processOrder(order, gateway)` over `new StripeGateway()`). Return values instead of mutating inputs or causing side effects (`calculateDiscount(cart): Discount` over mutating `cart.total`). Shrink the surface, because fewer methods and parameters mean fewer tests and higher leverage.

Done when callers and tests use one small interface as the full contract and internal seams stay hidden.
