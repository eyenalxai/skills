# Logic prototype

A single, self-contained HTML file (a **shareable demo**) that lets anyone drive a state model by clicking buttons. Use this when the question is about **business logic, state transitions, or data shape**. These are the kinds of things that look reasonable on paper but only feel wrong once you push them through real cases.

Because it is one file with nothing to install, you can hand it to a non-developer (a designer, a PM, a domain expert) and let them feel the model for themselves. Write it in their language, not the code's.

## When this is the right shape

- "I am not sure if this state machine handles the edge case where X then Y."
- "Does this data model actually let me represent the case where..."
- "I want to feel out what the API looks like before writing it."
- Anything where someone wants to **press buttons and watch state change**.

If the question is "what does this look like," this is the wrong branch. Use [UI.md](UI.md).

## Process

### 1. State the question

Before writing code, write down the state model and the question you are prototyping. Put one paragraph at the top of the demo in a visible intro rather than a code comment. A logic prototype that answers the wrong question is waste, so make the question explicit and checkable later, whether the owner is watching now or returning to it AFK.

### 2. Isolate the logic in a portable module

Put the logic that answers the question in a single `<script>` block written as a small, pure module that could be lifted out and dropped into the real codebase later. The page around it is throwaway. The module is not.

The shape depends on the question:

- **A pure reducer**: `(state, action) => state`. Use it when actions are discrete events and state is a single value.
- **A state machine**: explicit states and transitions. Use it when "which actions are legal right now" is part of the question.
- **A small set of pure functions** over a plain data type. Use it when there is no implicit current state, only transformations.
- **A class or module with a clear method surface**. Use it when the logic owns ongoing internal state.

Pick the shape that fits the question, not the one easiest to wire to a page. Keep the module pure, with all DOM access, `document` calls, and button handlers living in the page. Calls flow only from the page into the module, which makes the prototype useful past its own lifetime. Once the question is answered, the validated reducer, machine, or function set lifts into the real module on its own.

### 3. Build the shareable HTML file

One file uses plain HTML/CSS/JS and inline assets only, so it opens by double-click, runs directly in a browser with zero dependencies, and survives being emailed around. Anyone can run it by opening it.

Write it for a non-developer. Every label uses **domain language**, not code. Buttons and state read like the business, not the reducer. Explain in plain words what is happening.

Lay it out with a clean hierarchy, top to bottom:

1. **Title and one-line explanation** of what this demo lets you explore (the question from step 1).
2. **Current state**: the full relevant state as a readable panel with labeled fields, not a raw JSON dump, re-rendered after every click so the change is visible. Call out what changed where it helps a non-developer follow.
3. **Free-play buttons**: one button per action, always available, so anyone can poke at the model in any order. Each click dispatches its action and re-renders the state.
4. **Guided walkthroughs**: a set of **scenarios**, one per tab. Each tab holds a short plain-language description of the scenario (the situation it sets up and what to watch for) and underneath it, the ordered **buttons to press** for that scenario. Each step is a real button. Clicking it performs that action and moves to the next step. Starting a walkthrough resets to a known initial state so the scenario runs the same way every time.

Choose scenarios that show the awkward cases that are hard to reason about on paper, such as the happy path, a tricky edge case, and an attempt at something illegal.

Keep it restrained with clean typography, generous spacing, and one accent color. Keep animations and gimmicks out so the state and the buttons stay in focus.

### 4. Hand it over

Send the file, or open it for them. They click through the walkthroughs and free-play when they get to it. The interesting moments are when they say "wait, that cannot be possible" or "huh, I assumed X would be different". Those are the bugs in the _idea_, which is the point. If they want new actions or a new scenario, add them. Prototypes evolve.

### 5. Capture the answer and the prototype

Once the prototype has answered its question, capture the answer, then capture the prototype the way [SKILL](SKILL.md) describes. The logic-specific mapping lifts the validated reducer, machine, or function set into the real module as the absorbed decision. The HTML shell rides along to the throwaway branch that keeps the prototype as a primary source, and as one self-contained file it stays trivially re-runnable there.

## Anti-patterns

- **Keep tests out.** A prototype that needs tests is no longer a prototype.
- **Use in-memory state.** Wire a real database only when the question is specifically about persistence.
- **Answer one question.** Treat "what if we wanted to support X later" as out of scope because the prototype answers one question.
- **Keep the logic module pure.** Keep the page as a thin shell over the pure module so DOM references, `document` calls, and button handlers stay in the shell and the module remains liftable.
- **Use one standalone file.** Open it by double-click because a React app or a dev server defeats "shareable".
- **Keep the HTML shell out of production.** The page is optimized for being clicked through by hand. The logic module behind it is the part worth keeping.
