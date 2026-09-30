# Spawn — Delegation in Clean Contexts

> **Part of the [Product Book](Product-Book).** Baseline of observable product behaviour at `pi-schematic` @ `48b5241` (`main`, 2026-09-28). Rows are atomic; IDs are stable (`PB-SPAWN-<nn>` — never renumber or reuse).

`spawn` delegates a focused task to a child agent in a separate context and returns its concise result to the parent. This chapter covers the tool contract, inherited authority, model and capability routing, and completion behaviour. [Live child TUI rendering](Product-Book-TUI) is covered separately.

## 1. Tool contract

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-SPAWN-01 | The agent can delegate with the `spawn` tool. | `spawn/index.ts:659-665` |
| PB-SPAWN-02 | `prompt` is the required string describing the child's task. | `spawn/index.ts:303-309` |
| PB-SPAWN-03 | `group` optionally names a Model Group for the child's model route. | `spawn/index.ts:310-312` |
| PB-SPAWN-04 | `constraints` optionally declares capability requirements as a JSON object, not a string or array. | `spawn/index.ts:313-315` |
| PB-SPAWN-05 | Modality requirements have the shape `constraints: { modalities: { required: ["text", ...] } }`. | `spawn/index.ts:299-300` |
| PB-SPAWN-06 | Supported production modality names are `text`, `image`, and `reasoning`. | `model-groups/types.ts:4-6` |
| PB-SPAWN-07 | `thinking` optionally accepts `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max`. | `spawn/index.ts:316-322` |
| PB-SPAWN-08 | The child's task prompt asks for a concise final result under 2000 lines / 50 KB. | `spawn/index.ts:449-460` |

## 2. Child context and authority

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-SPAWN-09 | Each child starts in an in-memory session with its own context, not the parent's transcript. | `spawn/index.ts:449-460`, `spawn/index.ts:485-492` |
| PB-SPAWN-10 | Without a group, the child uses the parent's public model. | `model-groups/router.ts:109-118`, `model-groups/router.ts:201-211` |
| PB-SPAWN-11 | Without a group, the child uses the explicit `thinking` level if supplied, otherwise the parent's current thinking level. | `spawn/index.ts:401-412`, `spawn/index.ts:679-689` |
| PB-SPAWN-12 | The child starts in the parent's working directory. | `spawn/index.ts:485-491` |
| PB-SPAWN-13 | The child inherits active parent tools registered and executable in its session, including eligible MCP/extension tools. | `spawn/index.ts:225-241`, `spawn/index.ts:464-466` |
| PB-SPAWN-14 | The child gets its own notebook tools operating on the shared notebook state. | `spawn/index.ts:329-343` |
| PB-SPAWN-15 | The child prompt lists available notebook page names for on-demand reading rather than loading their bodies. | `spawn/index.ts:433-455` |
| PB-SPAWN-16 | Children cannot invoke `spawn` to create grandchildren. | `spawn/index.ts:231-240`, `spawn/index.ts:449-453` |
| PB-SPAWN-17 | Children cannot invoke `handoff`. | `spawn/index.ts:231-240`, `spawn/index.ts:284-286` |
| PB-SPAWN-18 | Under parent readonly posture, child `write` and `edit` tools are unavailable. | `spawn/index.ts:243-252`, `spawn/index.ts:483` |
| PB-SPAWN-19 | Under parent readonly posture, the child's `bash` tool uses the readonly guard. | `spawn/index.ts:254-278`, `spawn/index.ts:476-483` |

## 3. Group routing and capability requirements

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-SPAWN-20 | A named group is looked up by its exact name after trimming surrounding whitespace. | `model-groups/router.ts:201-211` |
| PB-SPAWN-21 | A known group selects only registry-resolved members with configured authentication. | `model-groups/router.ts:120-127`, `model-groups/router.ts:212-217` |
| PB-SPAWN-22 | Selection is uniform across the eligible member entries, with no no-repeat rule between calls. | `model-groups/router.ts:129-135` |
| PB-SPAWN-23 | When requirements are declared, selection preferentially draws only from usable members satisfying them. | `model-groups/router.ts:129-134` |
| PB-SPAWN-24 | A selected group entry's thinking level overrides explicitly supplied or inherited thinking, and is clamped to its model. | `model-groups/router.ts:138-147`, `spawn/index.ts:404-412` |
| PB-SPAWN-25 | An unknown group falls back visibly to the parent's model and thinking. | `model-groups/router.ts:201-211`, `spawn/renderer.ts:239-252` |
| PB-SPAWN-26 | A known group with zero model entries fails with a group-specific error. | `model-groups/router.ts:32-34`, `model-groups/router.ts:212-215` |
| PB-SPAWN-27 | A known group with no configured/authenticated usable entries fails rather than falling back. | `model-groups/router.ts:33-34`, `model-groups/router.ts:214-216` |
| PB-SPAWN-28 | By default, group modalities are derived from the union of member capabilities. | `model-groups/constraints/modalities.ts:39-56` |
| PB-SPAWN-29 | An explicit group modality override may narrow supported modalities but cannot add unsupported ones. | `model-groups/constraints/modalities.ts:39-70`, `model-groups/constraints/modalities.ts:78-80` |
| PB-SPAWN-30 | Declared capability requirements are checked against both the group's effective capabilities and the selected model. | `model-groups/router.ts:160-172`, `model-groups/router.ts:218-223` |
| PB-SPAWN-31 | Without a known group, declared requirements are still checked against the inherited parent model. | `model-groups/router.ts:160-172`, `model-groups/router.ts:201-223` |
| PB-SPAWN-32 | Unknown constraint keys and malformed requirement values fail before a child starts. | `spawn/index.ts:360-375`, `spawn/index.ts:404-414`, `spawn/index.ts:485-492` |
| PB-SPAWN-33 | Unmet modality requirements fail before child creation, reporting what's missing from the group and/or model. | `model-groups/router.ts:35-42`, `model-groups/router.ts:175-195`, `spawn/index.ts:405-414` |
| PB-SPAWN-34 | The selected public model is passed to a child-owned runtime; a child-runtime resolution failure does not trigger another model selection. | `spawn/index.ts:405-415`, `spawn/index.ts:485-492` |

## 4. Results, cancellation, and limits

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-SPAWN-35 | The child result uses text from the most recent assistant message containing text, not the child's full transcript. | `spawn/shared.ts:32-45`, `spawn/index.ts:568-608` |
| PB-SPAWN-36 | The result carries the effective child thinking level, outcome, and truncation flag. | `spawn/index.ts:493-496`, `spawn/index.ts:591-604` |
| PB-SPAWN-37 | When available, result details include child token, turn, and cost statistics. | `spawn/index.ts:154-173`, `spawn/index.ts:583-603` |
| PB-SPAWN-38 | Child result text is limited to its first 2000 lines and 50 KiB of UTF-8 text. | `spawn/index.ts:52-53`, `spawn/index.ts:79-104`, `spawn/index.ts:118-126` |
| PB-SPAWN-39 | A truncated result ends with a visible advisory asking for a shorter summary. | `spawn/index.ts:118-133` |
| PB-SPAWN-40 | Routed results identify the selected group, provider/model, and thinking level. | `spawn/index.ts:417-431`, `spawn/renderer.ts:239-245` |
| PB-SPAWN-41 | Unknown-group results visibly identify fallback to the parent's provider/model and thinking level. | `spawn/index.ts:424-431`, `spawn/renderer.ts:246-251` |
| PB-SPAWN-42 | An aborted child can return an explicit `aborted` outcome even with empty result text. | `spawn/index.ts:568-575`, `spawn/shared.ts:2` |
| PB-SPAWN-43 | A non-aborted child with no assistant text fails with `Child agent produced no output.` | `spawn/index.ts:568-574` |
| PB-SPAWN-44 | A running child responds to the tool's `AbortSignal`. | `spawn/index.ts:510-545` |
| PB-SPAWN-45 | Concurrent sibling spawns can run independently and return separate results. | `tests/unit/spawn.test.ts:1584-1642` |

## Limits, edge cases, and failure modes

Spawn also aborts live children on a parent session reset (`state.ts:217-241`, `state.ts:289-296`) and disposes each created child session on completion or failure (`spawn/index.ts:609-641`). A missing parent model fails before creation with `No model configured. Cannot spawn child agent.` (`spawn/index.ts:397-402`). There is no worktree isolation or per-child granular tool policy: the child shares the parent's working directory and authority (`spawn/index.ts:3-10`, `spawn/index.ts:485-492`). Routing makes one random choice per call, without weighting, health-based routing, retries, failover, or a selection optimizer (`model-groups/router.ts:129-147`, `spawn/index.ts:405-415`).

## Known gaps / open questions (not baseline rows)

No unintended spawn behaviour was established from the inspected code at this baseline.
