# Skills

The vocabulary of the mission flow that this repository teaches and follows.

## Language

**Mission**:
A bounded piece of work with a flow, approval gates, and one reviewable PR per ticket at the end.
_Avoid_: Job, project

**Mission document**:
The work item issue holding a mission's current state: frontier, concurrency cap, flow, gates, decisions, session plan, and outputs. Created or claimed after the first gate (except a fog map, which `wayfinder` creates before its decision gates). Updated only at boundaries; carries no history and no handoff log.
_Avoid_: Mission issue, mission file, plan

**Record**:
Short form of mission document. The same work item issue, never a second artifact.
_Avoid_: Mission issue, mission file

**Owner**:
The person whose words approve a decision gate and whose merge approves a PR gate. Never the agent, tracker, or handoff prompt.
_Avoid_: User, maintainer, stakeholder

**Ticket**:
One unit of work in a mission that ends with a reviewable PR.
_Avoid_: Task, job

**Frontier**:
The set of tickets whose prerequisites are satisfied and that no one has claimed. The wayfinder frontier holds decision tickets; the implementation frontier holds build tickets (run up to the cap of 10). The grill's open questions form a separate question frontier.
_Avoid_: Queue, backlog

**Wave**:
The frontier tickets a session runs together, up to the cap. A wave may include a stack of dependent tickets.
_Avoid_: Batch, sprint

**Stack**:
A chain of ticket PRs where each PR's base is its blocker's branch, allowing dependent work to proceed before the blocker merges. The owner merges bottom-up.
_Avoid_: Chain, queue

**Crew chief**:
The session that runs `implement-spec`, claims a multi-ticket frontier, spawns one worker subagent per ticket in isolated checkouts, reviews each PR, and reports the stack bottom-up. By default it is the mission session.
_Avoid_: Orchestrator, manager

**Worker**:
A subagent that implements one ticket inside `implement-spec`. Receives its ticket brief and context pointers, runs in its own checkout, and reports back. A worker is not a handoff.
_Avoid_: Child session, handoff

**Tracking key**:
A ticket id, mission id, or issue key identifying a tracker record. For the agent and tracker, never for owner-facing prose.
_Avoid_: Ticket name, issue number

**Plain name**:
A short description of the work in the owner's language, used in replies and handoffs instead of a tracking key.
_Avoid_: Id, key

**Plain words**:
Naming work by what it does rather than by a tracking key.
_Avoid_: Ticket language, tracker language

**Progress trail**:
The phase-by-phase state of a mission. Lives in the mission document and handoff prompts, never as a status header in replies.
_Avoid_: Status header, context block

**Gate**:
A decision point approved only by the owner's words in conversation (or by merge for the PR gate). Never granted by a record, tracker status, or handoff prompt.
_Avoid_: Checkpoint, approval step

**First gate**:
The gate after which the mission record is created: the scope and understanding gate on a Change, Bug, or Trivial, and the scope and spec gate on a Feature. A Fog map is created earlier by `wayfinder`.
_Avoid_: Initial approval, pre-gate

**Decision gate**:
A wayfinder gate resolving one decision ticket before the spec on a Fog path.
_Avoid_: Map approval, fog gate

**Scope and understanding gate**:
The gate after the grill. Approves the problem, rule changes, and file scope on a Change, Bug, or Trivial; folded into the scope and spec gate on a Feature or Fog.
_Avoid_: Scope gate (alone)

**Scope and spec gate**:
The single gate approving scope and the written spec together on a Feature or Fog path.
_Avoid_: Spec gate, scope gate (when naming the combined gate)

**Handoff**:
The chat prompt carrying mission state to a new session when work travels or context fills up. A phase change in the same session is not a handoff. Reports gates, never grants them.
_Avoid_: Summary, continuation
