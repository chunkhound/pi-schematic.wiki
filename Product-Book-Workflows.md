# Workflows — Repeat the Procedure, Not the Steering

> **Part of the [Product Book](Product-Book).** Baseline of observable product behaviour at `pi-schematic` @ `48b5241` (`main`, 2026-09-28). Rows are atomic; IDs are stable (`PB-WORKFLOW-<nn>` — never renumber or reuse).

This chapter specifies reusable saved-prompt and skill procedures: how an operator invokes them, supplies an argument, and attaches model-selection and readonly policy. It records policy effects, timing, and visible failure behaviour—not the procedure text a team chooses to write.

## 1. Saved procedures and invocation

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-WORKFLOW-01 | A project can store a reusable prompt as `.pi/prompts/<name>.md` and invoke it as `/<name>`. | `README.md:48-60` |
| PB-WORKFLOW-02 | Prompt-frontmatter fallback checks trusted `cwd/.pi/prompts/` before `~/.pi/agent/prompts/`. | `frontmatter-cache.ts:255-292` |
| PB-WORKFLOW-03 | A resolved prompt command takes precedence over same-named prompt files in either standard prompt directory. | `frontmatter-cache.ts:261-279` |
| PB-WORKFLOW-04 | A project prompt directory is considered only when the project is trusted. | `frontmatter-cache.ts:286-288` |
| PB-WORKFLOW-05 | A skill is invoked with `/skill:<name>`, while a prompt command is invoked with `/<name>`. | `index.ts:169-181` |
| PB-WORKFLOW-06 | Built-in, non-prompt slash commands do not acquire saved-prompt frontmatter policy from a same-named file. | `index.ts:621-623` |
| PB-WORKFLOW-07 | `description` supplies the human-facing description of a saved workflow. | `README.md:50-55` |
| PB-WORKFLOW-08 | `argument-hint` declares the expected argument shape presented for a saved workflow. | `README.md:51-55` |
| PB-WORKFLOW-09 | `$@` in a workflow body expands to the argument supplied after its slash command. | `README.md:58-60`, `README.md:114-114` |
| PB-WORKFLOW-10 | A saved workflow owns the repeatable procedure; a named Model Group owns the replaceable model choice. | `README.md:108-114` |

## 2. Frontmatter policy contract

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-WORKFLOW-11 | `readonly` accepts only the boolean values `true` and `false`. | `frontmatter-cache.ts:96-115` |
| PB-WORKFLOW-12 | `readonly: true` enables the session’s readonly posture when the invoked workflow is resolved. | `index.ts:238-260` |
| PB-WORKFLOW-13 | `readonly: false` disables the session’s readonly posture when the invoked workflow is resolved. | `index.ts:238-260` |
| PB-WORKFLOW-14 | `model-group` accepts a non-empty group name. | `frontmatter-cache.ts:96-115` |
| PB-WORKFLOW-15 | `model` accepts `<provider>/<model-id>`; only the first slash separates provider from model ID, so model IDs may themselves contain slashes. | `frontmatter-cache.ts:51-59` |
| PB-WORKFLOW-16 | `thinking` accepts `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max`. | `frontmatter-cache.ts:49-49`, `frontmatter-cache.ts:61-65` |
| PB-WORKFLOW-17 | A valid `model` selects that configured, authenticated model for the command. | `index.ts:270-287`, `index.ts:312-330` |
| PB-WORKFLOW-18 | An explicit `model` takes precedence over `model-group`; the TUI warns that the group was overridden. | `index.ts:312-330` |
| PB-WORKFLOW-19 | `model-group` routes the command through the named Model Group when no explicit model is supplied. | `index.ts:380-400` |
| PB-WORKFLOW-20 | A frontmatter `thinking` value overrides the Model Group’s thinking level. | `index.ts:362-374` |
| PB-WORKFLOW-21 | A frontmatter `thinking` value is clamped to the selected model’s capabilities. | `index.ts:324-327`, `index.ts:369-370` |
| PB-WORKFLOW-22 | `thinking` alone changes the current model’s thinking level without switching models. | `index.ts:403-415` |
| PB-WORKFLOW-23 | Successful frontmatter model and thinking changes remain in effect for later commands. | `README.md:143-143` |

## 3. Resolution timing and enforcement

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-WORKFLOW-24 | In the interactive TUI, `model`, `model-group`, and `thinking` resolve during idle `input`, before slash-command expansion. | `index.ts:611-642` |
| PB-WORKFLOW-25 | `readonly` resolution is deferred to `before_agent_start`, where complete skill metadata is available. | `index.ts:744-750` |
| PB-WORKFLOW-26 | Headless/RPC invocation ignores saved-workflow model-selection policy. | `index.ts:611-614` |
| PB-WORKFLOW-27 | Headless/RPC invocation also ignores saved-workflow readonly policy. | `index.ts:208-211` |
| PB-WORKFLOW-28 | During a streaming steer or follow-up, a command with `model`, `model-group`, or `thinking` frontmatter is blocked with a warning that it requires an idle agent. | `index.ts:417-429` |
| PB-WORKFLOW-29 | During a streaming steer or follow-up, a command with `readonly` frontmatter is blocked with a warning that it requires an idle agent. | `index.ts:424-428` |
| PB-WORKFLOW-30 | A streaming command without model-selection or readonly frontmatter continues rather than being blocked by this policy. | `index.ts:417-429` |
| PB-WORKFLOW-31 | Readonly posture is enforced at the tool boundary after a workflow activates it. | `index.ts:568-604` |

## 4. Visible failures and invalid policy

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-WORKFLOW-32 | An unknown, unauthenticated, unavailable, or failed-to-switch explicit model blocks command expansion and displays an error. | `index.ts:270-287`, `index.ts:312-327` |
| PB-WORKFLOW-33 | An unknown or unusable Model Group blocks command expansion and displays an error. | `index.ts:380-400` |
| PB-WORKFLOW-34 | A failed model switch records no successful model/group/thinking change entry. | `tests/unit/model-group-frontmatter.test.ts:949-968` |
| PB-WORKFLOW-35 | An invalid `readonly`, `model-group`, `model`, or `thinking` value is ignored and produces a TUI warning that identifies the field and source file. | `frontmatter-cache.ts:198-216`, `index.ts:183-193` |
| PB-WORKFLOW-36 | Malformed frontmatter or an unreadable workflow file is ignored with a TUI warning. | `frontmatter-cache.ts:198-216` |
| PB-WORKFLOW-37 | Invalid `thinking` does not prevent an otherwise valid explicit model from being applied; the invalid thinking value is warned and not applied. | `tests/unit/model-group-frontmatter.test.ts:477-508` |
| PB-WORKFLOW-38 | A failed model change leaves the current model and thinking level unchanged. | `index.ts:289-299`, `index.ts:324-327`, `index.ts:369-374` |
| PB-WORKFLOW-39 | A streaming model-selection block leaves model and thinking unchanged and records no successful selection entry. | `index.ts:417-429`, `tests/unit/model-group-frontmatter.test.ts:895-912` |

## Limits, edge cases, and failure modes

The frontmatter policy is only applied to a slash command’s first token: embedded slash text such as `/review/typo` does not select that workflow policy (`tests/unit/model-group-frontmatter.test.ts:914-947`). A missing frontmatter field is a no-op (`frontmatter-cache.ts:101-115`). Model selection requires an interactive TUI and an idle agent; headless/RPC callers must select model and readonly posture by their own invocation mechanism. Readonly is a workflow posture enforced by pi-schematic, not permission declared by the procedure text itself.

## Known gaps / open questions (not baseline rows)

None identified in the reviewed workflow-frontmatter scope.
