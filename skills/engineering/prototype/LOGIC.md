# Logic prototype

A runnable shell over a pure module that lets the owner drive a state model through real cases. Use this when the question is about **business logic, state transitions, or data shape**: the kind of thing that looks reasonable on paper but only feels wrong once you push it through real cases.

If the question is "what does this look like," this is the wrong branch. Use [UI.md](UI.md).

## Pick the shell

```text
Does the repo already have a web app with dev routes?
├── Yes → Build a dev-only route using the existing router and dev server, gated off production.
└── No  → Build one runnable script in the repo's language (bun, node, python, etc.) with interactive commands or scenario flags.
```

## Process

### 1. State the question

Before writing code, write down the state model and the question you are prototyping. Put one paragraph at the top of the route or script output rather than burying it in a code comment. A logic prototype that answers the wrong question is waste, so make the question explicit and checkable later.

### 2. Isolate the logic in a portable module

Put the logic that answers the question in one small, pure module that can lift directly into the real codebase later. The shell around it is throwaway; the module is not.

Pick the shape that fits the question, not the one easiest to wire to a shell:

- **A pure reducer**: `(state, action) => state`. Use when actions are discrete events and state is a single value.
- **A state machine**: explicit states and transitions. Use when "which actions are legal right now" is part of the question.
- **Pure functions** over a plain data type. Use when there is no implicit current state, only transformations.
- **A class or module with a clear method surface**. Use when the logic owns ongoing internal state.

Keep the module pure: no DOM, no CLI I/O, and no handlers reaching inside it. The shell calls into the module; nothing flows the other direction. Once the question is answered, the validated reducer, machine, or function set lifts into production code untouched.

### 3. Build the thin shell

Name it unmistakably as a prototype (include `prototype` in the path or filename) and follow existing repo conventions; never invent top-level structure. Gate web routes to non-production builds so a stray merge cannot ship them.

Use **domain language** from `GLOSSARY.md` for every label, action, and state field so the output reads like the business, not the reducer. Include four pieces in order:

1. **Title and one-line explanation** of the question from step 1.
2. **Current state**: labeled fields printed or rendered cleanly after every action (never a raw JSON dump), calling out what changed.
3. **Free-play actions**: one button or command per action, always available, so the owner can poke at the model in any order.
4. **Guided scenarios**: named walkthroughs covering the happy path, a tricky edge case, and an illegal action. Each scenario resets to a known initial state so it runs the same way every time.

For web routes, keep styling restrained: clean typography, generous spacing, one accent color, no animations.

### 4. Hand it over

Share the route URL or the single run command. The useful moments are when the owner says "wait, that cannot be possible" or "I assumed X would be different". Those are bugs in the idea, which is the point. Add actions or scenarios as questions evolve.

### 5. Capture the answer and clean up

Record the verdict in the work item issue or PR. Lift the validated pure module into real code, and move the throwaway shell to a throwaway branch (never `main`).

## Anti-patterns

- **Do not add tests.** A prototype that needs tests is no longer a prototype.
- **Do not wire it to the real database.** Use in-memory state unless the question is specifically about persistence.
- **Do not generalize.** No "what if we wanted to support X later." The prototype answers one question.
- **Do not blur the logic and the shell.** If the pure module touches the DOM or CLI I/O, it is no longer liftable.
- **Do not ship the shell into production.** Only the pure logic module belongs in real code.
