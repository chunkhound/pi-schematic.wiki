# Context Awareness — Advisory Pressure & the Primacy Zone

> **Part of the [Product Book](Product-Book).** Baseline of observable product behaviour at `pi-schematic` @ `48b5241` (`main`, 2026-09-28). Rows are atomic; IDs are stable (`PB-WATCHDOG-<nn>` — never renumber or reuse).

This chapter records how pi-schematic teaches and reminds an agent to manage a growing context: early, topic-aware advisory pressure; a reinforcing TUI signal; and the compact live context-management guidance injected into each agent run.

## 1. Pressure bands and visible context state

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-WATCHDOG-01 | The product treats roughly the first 30% of a context window as the practical “primacy zone,” because performance can degrade before the token limit is reached. | `docs/why.md:5` |
| PB-WATCHDOG-02 | Pressure bands and the high-usage warning are awareness aids, not an automatic compaction mechanism: the agent chooses whether to spawn or hand off. | `docs/why.md:42-44` |
| PB-WATCHDOG-03 | With no pending topic-boundary hint or requested handoff, ordinary watchdog reminders are omitted when usage is unavailable or below 30%. | `index.ts:885-892` |
| PB-WATCHDOG-04 | At 30–49% usage, the default reminder opens with `Context at <rounded>% — choose your next step by topic fit.` | `watchdog.ts:63-72` |
| PB-WATCHDOG-05 | At 50–69% usage, the default reminder opens with `Context at <rounded>% — topic discipline matters now.` | `watchdog.ts:63-72` |
| PB-WATCHDOG-06 | At 70% or higher, the default reminder opens with `Context at <rounded>% — topic discipline is urgent.` | `watchdog.ts:63-72` |
| PB-WATCHDOG-07 | The documented intent of the 30–49% tier is a primacy-zone reminder. | `CHANGELOG.md:149-150` |
| PB-WATCHDOG-08 | The documented intent of the 50–69% tier is to consider handoff soon. | `CHANGELOG.md:149-150` |
| PB-WATCHDOG-09 | The documented intent of the 70%+ tier is to warn that automatic compaction may trigger soon. | `CHANGELOG.md:149-150` |
| PB-WATCHDOG-10 | Ordinary reminders are throttled to one delivery on entry into each band: 30–49%, 50–69%, and 70%+. | `index.ts:895-904` |
| PB-WATCHDOG-11 | Returning below 30% clears the remembered watchdog band, allowing a later re-entry to receive a reminder. | `index.ts:885-892` |
| PB-WATCHDOG-12 | A delivered watchdog reminder is appended as a `custom` message of type `pi-schematic-watchdog` with `display: false`; it reaches the LLM without appearing in the visible conversation. | `index.ts:906-917` |
| PB-WATCHDOG-13 | Each `agent_end` records the latest valid context percentage; unavailable or malformed usage records `null` instead. | `watchdog.ts:127-138` |
| PB-WATCHDOG-14 | The status bar shows rounded `ctx <percent>%` with dim, accent, warning, and error tones for <30%, 30–49%, 50–69%, and >=70%, respectively. | `tui.ts:39-46` |
| PB-WATCHDOG-15 | A missing, negative, non-finite, or otherwise malformed context percentage renders as `ctx --%`. | `handoff/eligibility.ts:14-18`; `tui.ts:39-48` |
| PB-WATCHDOG-16 | Finite non-negative percentages are accepted without a 100% cap, so overflow usage remains displayable. | `handoff/eligibility.ts:14-18` |
| PB-WATCHDOG-17 | At >=70% valid usage, the TUI shows an above-editor warning widget; below 70% or with invalid usage, it removes that widget. | `tui.ts:71-84` |
| PB-WATCHDOG-18 | The high-usage widget tells an agent with an active topic: same topic → spawn; different topic → handoff. | `tui.ts:74-79` |
| PB-WATCHDOG-19 | The high-usage widget tells an agent with no topic to hand off soon unless it can assign a topic cleanly. | `tui.ts:77-79` |
| PB-WATCHDOG-20 | The high-usage widget switches to readonly-specific wording: same topic → spawn; different topic → the readonly handoff trigger. | `tui.ts:74-76` |

## 2. Topic and readonly-aware advice

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-WATCHDOG-21 | With an active notebook topic, a default reminder names that topic as the current semantic frame. | `watchdog.ts:75-82` |
| PB-WATCHDOG-22 | For work that still fits the active topic, the default reminder directs isolated noisy subtasks to `spawn`. | `watchdog.ts:75-82` |
| PB-WATCHDOG-23 | For work that no longer fits the active topic, the default reminder prefers a deliberate handoff when eligible, otherwise continued work until handoff is available. | `watchdog.ts:73-82` |
| PB-WATCHDOG-24 | With no active topic, the reminder asks the agent to assign a short stable topic; at urgent usage it either assigns one in the next clean context or now, according to handoff eligibility. | `watchdog.ts:84-91` |
| PB-WATCHDOG-25 | A pending topic change replaces the default reminder with one that names the old and new topics and calls the change a strong task-boundary signal. | `watchdog.ts:52-59`; `watchdog.ts:94-99` |
| PB-WATCHDOG-26 | A topic-boundary reminder recommends a handoff when eligible, but says it remains advisory while context is not ready. | `watchdog.ts:52-59` |
| PB-WATCHDOG-27 | A topic-boundary reminder explicitly permits continuing inline when the change was only a rename, not a real pivot. | `watchdog.ts:57-59` |
| PB-WATCHDOG-28 | Pending topic-boundary guidance is not suppressed below 30% or by ordinary band throttling. | `index.ts:885-904` |
| PB-WATCHDOG-29 | Changing readonly posture creates a one-shot, hidden `pi-schematic-readonly-nudge` so the LLM receives its current readonly constraints. | `index.ts:820-841` |
| PB-WATCHDOG-30 | In readonly mode with neither a pending handoff nor a topic boundary, regular watchdog reminders are suppressed rather than repeated. | `index.ts:844-868` |
| PB-WATCHDOG-31 | In readonly mode, an eligible human-set topic boundary activates the same temporary handoff exception as an explicit `/handoff`, and the UI warns that the handoff must be completed before normal work continues. | `readonly-boundary.ts:18-25`; `readonly-boundary.ts:34-48`; `notifications.ts:83-85` |
| PB-WATCHDOG-32 | An ineligible human topic boundary in readonly mode remains advisory and is retained for later promotion; it is not promoted until context is handoff-eligible. | `index.ts:849-864`; `state.ts:27-32` |
| PB-WATCHDOG-33 | A handoff is eligible only when measured or estimated context reaches 30,000 tokens. | `handoff/eligibility.ts:1-2`; `handoff/eligibility.ts:36-39` |

## 3. The teaching surface injected before an agent starts

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-WATCHDOG-34 | Before each agent start, pi-schematic appends its context-management primer to the system prompt. | `index.ts:752-767` |
| PB-WATCHDOG-35 | The primer teaches “one context, one topic” and says to hand off when an ask no longer matches the topic. | `system-prompt.ts:8-12` |
| PB-WATCHDOG-36 | The primer teaches a planning choice: delegate substantial same-topic work with `spawn`; prefer handoff when the work no longer fits the topic. | `system-prompt.ts:13-19` |
| PB-WATCHDOG-37 | The primer teaches that child agents isolate noise and return condensed results, preserving the parent as an orchestrator. | `system-prompt.ts:25-29` |
| PB-WATCHDOG-38 | The primer defines the notebook as a two-tier, work-stream cache: discard recoverable code facts and keep refreshed guidance, decisions, design, scope, and working memory. | `system-prompt.ts:31-36` |
| PB-WATCHDOG-39 | The primer directs the agent to use `notebook_index` and then `notebook_read` only for relevant pages, rather than pre-loading notebook bodies. | `system-prompt.ts:38-45` |
| PB-WATCHDOG-40 | The primer makes the active topic the semantic frame: same-topic work biases to spawn and a different topic biases to handoff. | `system-prompt.ts:47-51` |
| PB-WATCHDOG-41 | The injected active-topic section identifies the topic and its source, and treats a missing topic as a prompt to establish one; human-set topics are authoritative. | `index.ts:769-779` |
| PB-WATCHDOG-42 | When Model Groups exist, the system prompt lists each group’s name and effective modalities/constraints, but explicitly withholds provider/model membership, thinking level, authentication, validation, and storage details. | `index.ts:455-462` |
| PB-WATCHDOG-43 | Model Group guidance tells the agent to use an explicitly requested known group exactly, to pass required capabilities, and not to substitute another group if the requested group lacks them. | `index.ts:458-462` |
| PB-WATCHDOG-44 | When notebook pages exist, the system prompt lists them in sorted order with each name and a preview capped at 80 characters of its first line. | `index.ts:786-797` |
| PB-WATCHDOG-45 | The notebook listing directs the agent to fetch pages by `notebook_read` and never paste page bodies into prompts; full bodies are not inlined. | `index.ts:798-801` |

## Limits, edge cases, and failure modes

The ordinary pressure bands only inject advice; they do not themselves start compaction or call a tool. A readonly human topic boundary is a separate exception: once the 30,000-token handoff threshold is met, it creates a temporary handoff path. Context usage is rounded for copy and status rendering. Invalid percentages have no ordinary low-usage reminder and show `ctx --%`; valid values above 100% are retained rather than capped. The live notebook index intentionally exposes a short first-line preview, not a full page body.

## Known gaps / open questions (not baseline rows)

- **Gap — 70% message mismatch:** the changelog says the 70%+ tier warns that automatic compaction may trigger soon (`CHANGELOG.md:149-150`), but the current generated default nudge says only that topic discipline is urgent (`watchdog.ts:63-72`).
