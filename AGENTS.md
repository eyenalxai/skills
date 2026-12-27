# Skills

A personal skill set for the mission flow and the workflow skills it builds on.

## Rules

- Skills are markdown. Keep `SKILL.md` concise and process-driven, with reasoning for every non-obvious rule.
- Before writing or editing any skill, load `emil-writing-skills` and `emil-unslop-writing` with the Skill tool. Every line must change what the agent does.
- Phrase every rule as an affirmative action the agent must take, and use periods or commas for punctuation across skills, docs, and artifacts.
- During skill runs, write only the skill's own outputs. ADRs, project docs, and glossary files belong to their own workflows. Findings files written by evidence gathering or parallel investigation work must carry the `Do not use as source of truth` warning at the top.
- **Skills are self-contained and composable.** In every `skills/*/SKILL.md`, describe capabilities, inputs, outputs, and boundaries in plain terms so the agent can compose matching skills from the available skills list.
- Protect main context. Orient only from `AGENTS.md`, `docs/agents/issue-tracker.md`, and one tracker lookup, then stop orienting. Limit inline reads to one small known file under 300 lines or one symbol lookup per turn. Route multi-file, large-file, external-repo, multi-skill, and skill-set investigations to one parallel batch of read-only subagents using one worker when one lens suffices and 5 to 16 workers when the lenses are disjoint. Each worker writes a raw report to `/tmp/opencode/` with the warning banner and returns only a bounded cited summary. Check prompt context at the start of every turn, stop direct reading and delegate or hand off at 100k tokens or 25 percent of the model window, whichever comes first, and hand off before 200k tokens or 50 percent, whichever comes first. When parallel delegation is unavailable, stop and name the missing capability instead of falling back to inline reads. Treat every loaded or @mentioned skill as an active execution contract and list its phases before the first substantive read. Why: raw file volume in the main context evicts decision state and forces rereads.
- When multiple loaded skills overlap, the narrower specialist skill takes priority.
- Global pushback trigger, stated here and in `README.md` only so individual skills stay focused on their own procedures. When the owner challenges a finding, recommendation, or fact, check it with a falsifiable test before replying. Stop on failure and leave preferences to the owner.
- Deliver handoff prompts in chat only and keep them separate from issues, PRs, commits, repo files, and mission documents. Treat a prompt shape in a skill as a template and deliver the filled prompt in chat.
- A decision gate is approved only by the owner's words in the current conversation. An owner-invoked standing-authorization mode in the current conversation may approve a gate after its checklist passes, and the record records the approval method. The PR gate is approved only by merge. Record only approvals the owner has actually given in the current conversation. A handoff prompt reports a gate without granting it.
- Create or update the mission record at or after the first gate, except for a map issue on the fog path. Use the work item issue itself (bug/change issue, spec, or map) as the mission document in place of a separate `Mission:` issue.
- Keep the record a current-state snapshot updated only at boundaries (gate, handoff, scope change, or error fix), and leave per-decision comments and history (prior attempts, sessions, issues, missions, or versions) out.
- State every decision in neutral, general language reflecting current state only, using your own wording and omitting decision-maker names, in every artifact (issues, comments, PR bodies, commits, specs, tickets, handoffs, reviews). Each artifact-producing skill repeats this rule because skills can load independently.
- Gates depend on scope. Change, Bug, and Trivial use only the scope and understanding gate plus the PR gate. Spec and ticket gates are marked `not used`, and `skipped` stays unused.
- Keep `README.md` in sync whenever a skill is added, renamed, or removed.
- Use stacked PRs when work spans dependent tickets or layers (such as an enabling refactor before a behavior change), with each PR targeting the branch it builds on and layers merged bottom-up. Keep cohesive single-layer edits as one PR.
- Install with `bunx --bun skills add eyenalxai/skills -g -s '*' -a universal -y`.
- This fork targets the universal agent.

## Scope

This fork keeps the mission-flow skills, utilities, and workflow skills listed in `README.md`, all flat under `skills/<name>/`.

## Agent skills

### Issue tracker

Linear for issues and specs, and GitHub for pull requests. Use the `rata` CLI for Linear operations. See `docs/agents/issue-tracker.md`.

### Triage labels

Triage roles map to `Bug`, `Improvement`, `Feature`, `Needs Triage`, `Needs Info`, `Ready For Agent`, `Ready For Human`, `Cancelled`, and `Duplicated`, with color families recorded for each label. Fog mapping labels use a violet-to-pink family. See `docs/agents/triage-labels.md`.
