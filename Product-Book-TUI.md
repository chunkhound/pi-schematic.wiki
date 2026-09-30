# TUI & Observability

> **Part of the [Product Book](Product-Book).** Baseline of observable product behaviour at `pi-schematic` @ `48b5241` (`main`, 2026-09-28). Rows are atomic; IDs are stable (`PB-TUI-<nn>` — never renumber or reuse).

This chapter records what an operator can see and operate in Pi's terminal UI: live status and pressure cues, interactive commands, spawned-agent rendering, inline tool output, and UI-facing failure handling.

## 1. Status bar and context pressure

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-TUI-01 | The status bar shows context usage as rounded `ctx N%` when Pi reports a valid percentage. | `tui.ts:40-46` |
| PB-TUI-02 | The context status shows `ctx --%` when context usage is unavailable or malformed. | `tui.ts:40-49` |
| PB-TUI-03 | Context pressure is colour-banded: green/dim below 30%, yellow/accent from 30% through 49%, orange/warning from 50% through 69%, and red/error at 70% or more. | `tui.ts:43-45` |
| PB-TUI-04 | A nonempty notebook appears in the status bar as `📒 N`. | `tui.ts:51-54` |
| PB-TUI-05 | An empty notebook remains discoverable as dim `📒 0`. | `tui.ts:51-55` |
| PB-TUI-06 | A set notebook topic appears as `🧭 <topic>` in the status bar. | `tui.ts:64-68` |
| PB-TUI-07 | An unset notebook topic appears as dim `🧭 -`. | `tui.ts:64-68` |
| PB-TUI-08 | Readonly mode adds a warning-coloured `🔒 readonly` status indicator; it disappears when readonly is off. | `tui.ts:58-62` |
| PB-TUI-09 | At valid context usage of 70% or more, a warning widget is shown above the editor. | `tui.ts:72-81` |
| PB-TUI-10 | With an active topic, the high-usage widget tells the agent to spawn for same-topic work and handoff for different-topic work. | `tui.ts:75-78` |
| PB-TUI-11 | Without an active topic, the high-usage widget says to handoff soon unless a topic can be assigned cleanly. | `tui.ts:77-78` |

## 2. Commands, shortcuts, and interactive overlays

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-TUI-12 | `/notebook <topic>` sets a human-owned active topic, reports it by notification, and refreshes the indicators. | `index.ts:649-664` |
| PB-TUI-13 | Bare `/notebook` does nothing when no UI is attached. | `index.ts:666-668` |
| PB-TUI-14 | In the TUI, bare `/notebook` opens a selector headed with the current page count. | `index.ts:670-680` |
| PB-TUI-15 | The notebook selector lists pages alphabetically and displays at most ten rows at once. | `index.ts:680-700` |
| PB-TUI-16 | An empty notebook selector says to use `notebook_write` and offers Escape to close. | `index.ts:684-686`, `index.ts:721-724` |
| PB-TUI-17 | A nonempty notebook selector advertises up/down navigation, Enter selection, and Escape close. | `index.ts:721-724` |
| PB-TUI-18 | Selecting a notebook page shows its body in the overlay, truncated to 500 characters plus `...` only for display. | `index.ts:704-714` |
| PB-TUI-19 | After a page body is displayed, any key closes the notebook overlay. | `index.ts:712-731` |
| PB-TUI-20 | `/handoff` with no direction shows `Usage: /handoff <direction>` as a TUI error. | `handoff/command.ts:25-30` |
| PB-TUI-21 | A requested handoff shows either `🤝 Handoff requested — waiting for eligible context` or `🤝 Handoff required — ready to compact` according to eligibility. | `handoff/copy.ts:3-6`, `handoff/command.ts:52-60` |
| PB-TUI-22 | A queued or running compaction uses the status text `🤝 Handoff in progress`. | `handoff/copy.ts:8`, `handoff/tool.ts:342-343` |
| PB-TUI-23 | `/readonly` toggles readonly only in an attached UI and notifies the operator whether it is enabled or disabled. | `index.ts:491-510` |
| PB-TUI-24 | `Ctrl+Shift+R` toggles readonly only while Pi is idle. | `index.ts:519-524` |

## 3. Model Groups manager

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-TUI-25 | `/model-groups` opens its manager only in TUI mode; RPC mode receives `/model-groups requires TUI mode`. | `model-groups/command.ts:7-16` |
| PB-TUI-26 | The manager list displays boot-validation counts and marks groups with visible degraded, unavailable, override, or capability warnings. | `model-groups/tui.ts:654-679` |
| PB-TUI-27 | The manager lets the operator add a group and asks for confirmation before deleting a selected group. | `model-groups/tui.ts:675-677`, `model-groups/tui.ts:832-842` |
| PB-TUI-28 | The manager's add-model flow selects provider, searchable model, then thinking level, and its picker only offers authenticated models. | `model-groups/tui.ts:257-281`, `model-groups/tui.ts:803-829`, `model-groups/tui.ts:862-878` |

## 4. Spawn live rendering

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-TUI-29 | A collapsed `spawn` call shows up to three prompt lines and tells the operator when more lines are available by expansion. | `spawn/renderer.ts:53`, `spawn/renderer.ts:1290-1315` |
| PB-TUI-30 | A collapsed live child view identifies the selected model or routed group/model and its thinking level. | `spawn/renderer.ts:229-243`, `spawn/renderer.ts:984-992` |
| PB-TUI-31 | A running child view shows a real-time last-action summary for thinking, assistant text, or tool activity. | `spawn/renderer.ts:993-998`, `spawn/renderer.ts:1130-1141`, `spawn/renderer.ts:1212-1238` |
| PB-TUI-32 | A collapsed child view previews at most five lines of its last assistant output and reports remaining lines. | `spawn/renderer.ts:51`, `spawn/renderer.ts:1004-1017` |
| PB-TUI-33 | A child view includes token/cost statistics when those details are available. | `spawn/renderer.ts:302-316`, `spawn/renderer.ts:1019-1023` |
| PB-TUI-34 | An expanded child view renders its full message-component history indented by four spaces. | `spawn/renderer.ts:52`, `spawn/renderer.ts:1030-1051` |
| PB-TUI-35 | Once a child's first result renders, the parent owns its live view, and disposing the parent session aborts and cleans up a still-live child. | `spawn/renderer.ts:715-750`, `spawn/renderer.ts:1336-1343` |
| PB-TUI-36 | Child output re-renders when the terminal width, expanded state, or image-display setting changes; otherwise the cached rendering is reused. | `spawn/renderer.ts:951-967` |
| PB-TUI-37 | Bursty streaming updates from a child are batched and rendered on a roughly 30 FPS cadence, keeping the parent TUI responsive during high-frequency output. | `spawn/renderer.ts:62`, `spawn/renderer.ts:348-441`, `spawn/renderer.ts:1251-1271` |
| PB-TUI-38 | Malformed child events, missing tool definitions, and failed child-event subscriptions degrade the child display instead of crashing the parent TUI. | `spawn/renderer.ts:199-205`, `spawn/renderer.ts:660-669`, `spawn/renderer.ts:824-837`, `spawn/renderer.ts:1251-1271` |

## 5. Inline tool output, notifications, and safe diagnostics

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-TUI-39 | An inline `notebook_write` call shows the page name and its first-line preview. | `notebook/tools.ts:88-96` |
| PB-TUI-40 | A completed `notebook_write` renders `✓ Saved "<name>"` with its preview; expanding it also lists current page names. | `notebook/tools.ts:99-110` |
| PB-TUI-41 | A successful `notebook_read` renders `✓ "<name>"` and reveals the full body only when expanded. | `notebook/tools.ts:155-169` |
| PB-TUI-42 | A missing `notebook_read` renders `✗ "<name>" not found`. | `notebook/tools.ts:155-162` |
| PB-TUI-43 | `notebook_index` renders `📒 N page(s)`, expands to the page list, and renders `📒 (empty)` for no pages. | `notebook/tools.ts:221-231` |
| PB-TUI-44 | Model Group configuration and boot-validation problems are delivered as warning notifications rather than silently ignored. | `index.ts:939-950` |
| PB-TUI-45 | A child result is capped at 2,000 lines or 50 KB and reports an advisory when truncation occurs. | `spawn/index.ts:52-53`, `spawn/index.ts:108-132` |

## Limits, edge cases, and failure modes

The high-usage widget is removed below 70% or when usage cannot be normalized. `/notebook` and the readonly toggle are deliberately no-ops without an attached UI; `/model-groups` explicitly rejects RPC use. The 500-character notebook-body cap applies to the overlay display, not the stored page or `notebook_read` result. Spawn rendering preserves responsiveness by retaining only the newest high-frequency streaming state until its next frame; a render failure is retried on a later frame. `spawn` cleanup failures are surfaced as a TUI error when UI is available. `tui.ts:72-82`; `index.ts:491-492`; `model-groups/command.ts:9-16`; `spawn/index.ts:111-116`; `spawn/renderer.ts:399-440`.

## Known gaps / open questions (not baseline rows)

**TUI-1 — unsafe diagnostic path:** `runtime-singletons.ts` calls `console.warn` when replacing singletons while a write lock has pending operations. The repository's TUI safety rule says extension-host `console.*`/stderr output corrupts Pi's ANSI rendering, so this path can visibly corrupt the UI. It is an exceptional path (test harness / late re-registration), so production exposure is low. `runtime-singletons.ts:76-90`; `AGENTS.md:1-5`.
