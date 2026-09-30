# Readonly — Research Guardrail

> **Part of the [Product Book](Product-Book).** Baseline of observable product behaviour at `pi-schematic` @ `48b5241` (`main`, 2026-09-28). Rows are atomic; IDs are stable (`PB-READONLY-<nn>` — never renumber or reuse).

Readonly is a session posture for research and review: it keeps ordinary reading and delegation available while restricting editing and filesystem mutation. Its shell protection depends on the host platform and is a coding guardrail, not a hardened security boundary.

## 1. Activating and retaining the posture

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-READONLY-01 | `/readonly` toggles readonly on or off in the interactive session. | `index.ts:491-516` |
| PB-READONLY-02 | `Ctrl+Shift+R` toggles readonly only when the agent is idle. | `index.ts:519-524` |
| PB-READONLY-03 | `--readonly` is a boolean startup flag, off by default. | `index.ts:485-489` |
| PB-READONLY-04 | A session without saved readonly entries starts readonly when `--readonly` is true. | `readonly-rehydration.ts:27-33` |
| PB-READONLY-05 | An interactive prompt or skill with `readonly: true` enables readonly when invoked. | `frontmatter-cache.ts:96-117`, `index.ts:223-248` |
| PB-READONLY-06 | An interactive prompt or skill with `readonly: false` disables readonly when invoked. | `frontmatter-cache.ts:96-117`, `index.ts:223-248` |
| PB-READONLY-07 | Readonly frontmatter takes effect at `before_agent_start`, rather than at initial slash-command input. | `index.ts:642-645`, `index.ts:754-759` |
| PB-READONLY-08 | Readonly frontmatter requires a boolean value; invalid values are ignored with a warning. | `frontmatter-cache.ts:101-117`, `frontmatter-cache.ts:203-218`, `index.ts:227-234` |
| PB-READONLY-09 | A prompt/skill with readonly frontmatter invoked during streaming is not executed; the UI warns that it requires an idle agent. | `index.ts:425-438`, `notifications.ts:170-172` |
| PB-READONLY-10 | Headless/RPC input does not apply interactive slash-command readonly frontmatter. | `index.ts:208-215`, `index.ts:612-615` |
| PB-READONLY-11 | `/readonly` does nothing when no UI is attached. | `index.ts:491-492` |
| PB-READONLY-12 | A toggle records its new posture in the session. | `index.ts:491-505` |
| PB-READONLY-13 | Resuming a session or navigating `/tree` restores the latest saved readonly posture on the active branch. | `readonly-rehydration.ts:13-26`, `index.ts:950-952`, `index.ts:961-973` |
| PB-READONLY-14 | A saved off posture overrides `--readonly` when that branch is resumed. | `readonly-rehydration.ts:19-33` |

## 2. Parent tool boundary and shell policy

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-READONLY-15 | While readonly is on, calling `write` is blocked with an explicit reason instead of silently succeeding. | `index.ts:582-589`, `notifications.ts:54-55` |
| PB-READONLY-16 | While readonly is on, calling `edit` is blocked with an explicit reason instead of silently succeeding. | `index.ts:582-589`, `notifications.ts:54-55` |
| PB-READONLY-17 | Parent `write` and `edit` remain advertised but are blocked at call time. | `index.ts:571-588` |
| PB-READONLY-18 | Readonly bash permits non-mutating commands. | `readonly-bash.ts:14-24`, `readonly-bash.ts:112-140` |
| PB-READONLY-19 | Readonly bash permits filesystem writes inside the OS temporary directory. | `readonly-bash.ts:16-23`, `os-sandbox.ts:117-145` |
| PB-READONLY-20 | The command classifier blocks recognized write redirects outside the OS temporary directory. | `readonly-bash.ts:125-128` |
| PB-READONLY-21 | The command classifier blocks recognized filesystem mutations targeting outside the OS temporary directory. | `readonly-bash.ts:130-131`, `readonly-bash.ts:259-267` |
| PB-READONLY-22 | Known package-manager mutation commands are blocked even when pointed at a temporary path. | `readonly-bash.ts:23-26`, `readonly-bash.ts:287-295` |
| PB-READONLY-23 | A blocked bash tool call reports the reason and original command. | `notifications.ts:29-31`, `index.ts:598-602` |
| PB-READONLY-24 | A non-string bash command is rejected as invalid input while readonly is on. | `readonly-bash.ts:1092-1099` |
| PB-READONLY-25 | macOS uses `sandbox-exec` when functional, denying file writes outside allowed OS-temp paths and `/dev/null`. | `os-sandbox.ts:38-43`, `os-sandbox.ts:75-88`, `os-sandbox.ts:129-146` |
| PB-READONLY-26 | Linux uses functional `bwrap` when available, presenting a read-only root and writable temporary storage. | `os-sandbox.ts:38-45`, `os-sandbox.ts:56-73`, `os-sandbox.ts:207-229` |
| PB-READONLY-27 | Linux without functional `bwrap` falls back to command classification alone. | `os-sandbox.ts:38-48`, `readonly-bash.ts:1100-1114` |
| PB-READONLY-28 | Windows has no syscall-level readonly sandbox here; bash relies on the command classifier alone. | `os-sandbox.ts:38-48`, `readonly-bash.ts:1100-1114` |
| PB-READONLY-29 | The classifier checks commands even when an OS sandbox is available; a classified unsafe command is rejected before launch. | `readonly-bash.ts:1100-1107` |

## 3. Delegation, topic changes, and handoff

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-READONLY-30 | A spawned child inherits the parent's readonly posture at spawn time. | `spawn/index.ts:437-458`, `spawn/index.ts:466-483` |
| PB-READONLY-31 | A readonly child does not receive `write` or `edit` in its tool list. | `spawn/index.ts:244-252`, `spawn/index.ts:482-484` |
| PB-READONLY-32 | A readonly child's bash runs through the same readonly command guard as the parent's. | `spawn/index.ts:255-277`, `index.ts:598-606` |
| PB-READONLY-33 | Children cannot call `handoff`, including while readonly. | `spawn/index.ts:238-241` |
| PB-READONLY-34 | Readonly blocks an agent-initiated `handoff` unless a temporary exception is pending. | `index.ts:591-596`, `notifications.ts:57-58` |
| PB-READONLY-35 | `/handoff <direction>` reserves the temporary handoff exception in readonly mode without removing the write/edit guard. | `handoff/command.ts:26-49`, `notifications.ts:83-85` |
| PB-READONLY-36 | Changing an existing notebook topic through `/notebook <topic>` can authorize a readonly handoff only if usage meets the handoff threshold. | `notebook/topic.ts:30-41`, `index.ts:649-663`, `readonly-boundary.ts:19-25` |
| PB-READONLY-37 | The handoff eligibility threshold is 30,000 estimated context tokens; a too-small or unknown context is not eligible. | `handoff/eligibility.ts:1-2`, `handoff/eligibility.ts:22-38` |
| PB-READONLY-38 | A human topic change before that threshold is advisory until eligible, rather than immediately authorizing handoff. | `index.ts:850-867`, `notifications.ts:93-99` |
| PB-READONLY-39 | An agent-originated topic boundary cannot grant a readonly handoff exception. | `readonly-boundary.ts:19-32`, `index.ts:850-853` |
| PB-READONLY-40 | After successful handoff, a still-enabled readonly posture is reannounced to the next context. | `handoff/tool.ts:154-165`, `index.ts:820-840` |

## 4. Visibility and command exceptions

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-READONLY-41 | The status bar shows `🔒 readonly` while readonly is enabled and removes it when disabled. | `tui.ts:64-68` |
| PB-READONLY-42 | Toggling readonly notifies the operator of the new posture. | `index.ts:503-512`, `notifications.ts:66-75` |
| PB-READONLY-43 | The agent receives a one-shot hidden context nudge when readonly changes, rather than a repeated readonly warning every turn. | `index.ts:820-843`, `index.ts:844-867` |
| PB-READONLY-44 | At 70%+ context, the TUI warning in readonly mode directs same-topic work to spawn and different-topic work to an eligible handoff trigger. | `tui.ts:72-85` |
| PB-READONLY-45 | `/notebook` is exempt from workflow frontmatter interception, so the operator can inspect or change the active topic while readonly. | `index.ts:130-134`, `index.ts:624-625`, `index.ts:649-675` |

## Limits, edge cases, and failure modes

Readonly is a **coding-agent guardrail, not a hardened security boundary** (`index.ts:573-575`, `spawn/index.ts:475-476`). Its strongest filesystem protection is on macOS/Linux when a functional sandbox binary is available; Windows and unsandboxed Linux depend on best-effort shell classification (`os-sandbox.ts:38-48`, `readonly-bash.ts:1092-1114`). Interpreter one-liners such as `node -e` and `python -c` can execute programmatic writes that the classifier does not parse (`readonly-bash.ts:28-36`, `readonly-bash.ts:198-208`); piped `xargs` can obtain mutation arguments from stdin after classification (`readonly-bash.ts:37-40`, `readonly-bash.ts:239-256`). Unknown commands are allowed by the classifier (`readonly-bash.ts:16-20`, `readonly-bash.ts:259-267`). When an OS sandbox rejects a filesystem write, the command can emit a readonly-specific notice recommending `/readonly` or the OS temp dir (`os-sandbox.ts:164-180`, `notifications.ts:14-15`).

## Known gaps / open questions (not baseline rows)

None confirmed beyond the documented, intentional guardrail limitations above.
