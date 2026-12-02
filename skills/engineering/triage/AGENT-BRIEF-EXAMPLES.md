# Agent brief examples

The examples below apply the principles in [AGENT-BRIEF.md](AGENT-BRIEF.md).

## Agent brief: bug

```markdown
## Agent Brief

**Category:** bug
**Summary:** Skill description truncation drops mid-word, producing broken output

**Current behavior:**
When a skill description exceeds 1024 characters, it is truncated at exactly
1024 characters regardless of word boundaries. This produces descriptions
that end mid-word (e.g. "Use when the user wants to confi").

**Desired behavior:**
Truncation breaks at the last word boundary before 1024 characters and
appends "..." to indicate truncation.

**Key interfaces:**
- The `SkillMetadata` type's `description` field: no type change, but the
  validation or processing logic that populates it respects word boundaries
- Any function that reads SKILL.md frontmatter and extracts the description

**Acceptance criteria:**
- [ ] Descriptions under 1024 chars are unchanged
- [ ] Descriptions over 1024 chars are truncated at the last word boundary
      before 1024 chars
- [ ] Truncated descriptions end with "..."
- [ ] The total length including "..." does not exceed 1024 chars

**Out of scope:**
- Changing the 1024 char limit itself
- Multi-line description support
```

## Agent brief: enhancement

```markdown
## Agent Brief

**Category:** enhancement
**Summary:** Add saved filter presets to `triage list`

**Current behavior:**
`triage list` accepts filters as flags. Repeating a common filter set means
retyping every flag, and there is no way to share a filter set with another
person.

**Desired behavior:**
A `--preset <name>` flag applies a named filter set stored in the existing
config file. `triage preset save <name>` writes the current filter flags to
that config. Unknown preset names fail with the list of available presets.

**Key interfaces:**
- `triage list --preset <name>`: applies the stored flags after explicit
  flags, so explicit flags win
- `triage preset save <name>`: stores the current flag set under the name,
  replacing an existing preset with the same name
- The config file's existing schema gains a `presets` object; no new file

**Acceptance criteria:**
- [ ] `--preset <name>` applies every stored flag
- [ ] Explicit flags override the matching stored flag
- [ ] An unknown preset exits nonzero and lists available names
- [ ] Saving an existing name replaces it without duplicating entries

**Out of scope:**
- Syncing presets between machines
- Presets for commands other than `triage list`
```

## Agent brief: PR

For a PR, "Current behavior" describes the state of the diff, and the brief asks the agent to finish or fix it rather than build from scratch.

```markdown
## Agent Brief

**Category:** enhancement
**Summary:** Finish the contributor's `--json` output flag for `triage list`

**Current behavior:**
The PR adds a `--json` flag that serializes the issue list to JSON. The happy
path works and the diff matches the project's command structure. Two gaps
remain: errors print as plain text (not JSON), and the new flag has no test
coverage.

**Desired behavior:**
With `--json`, all output including errors is well-formed JSON on stdout,
and the command's exit codes stay unchanged. The existing readable output
is untouched when the flag is absent.

**Key interfaces:**
- The command's error path emits `{ "error": string }` under `--json`
  instead of the plain-text error
- Reuse the existing serializer the PR already added; do not introduce a second

**Acceptance criteria:**
- [ ] `triage list --json` emits valid JSON for both success and error cases
- [ ] Exit codes match the non-JSON command
- [ ] A test covers the `--json` success output and one error case
- [ ] Default (non-JSON) output is byte-for-byte unchanged

**Out of scope:**
- Adding `--json` to any other command
- Changing the JSON shape of the success payload the PR already defined
```

## Counterexample: a failing brief

```markdown
## Agent Brief

**Summary:** Fix the triage bug

**What to do:**
The triage thing is broken. Look at the main file and fix it.
The function around line 150 has the issue.

**Files to change:**
- src/triage/handler.ts (line 150)
- src/types.ts (line 42)
```

Why it fails:

- No category
- Vague description ("the triage thing is broken")
- References file paths and line numbers that go stale
- No acceptance criteria
- No scope boundaries
- No current or desired behavior
