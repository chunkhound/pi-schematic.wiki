# Model Groups — Roles Independent of Providers

> **Part of the [Product Book](Product-Book).** Baseline of observable product behaviour at `pi-schematic` @ `48b5241` (`main`, 2026-09-28). Rows are atomic; IDs are stable (`PB-GROUPS-<nn>` — never renumber or reuse).

Model Groups name reusable delegation roles independently of their replaceable provider/model members. This chapter records their configuration, interactive manager, advertised capabilities, and child-routing contract.

## 1. Names, scopes, and persistence
| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-GROUPS-01 | A group name maps to a list of provider/model references, each optionally carrying its own thinking level. | `model-groups/types.ts:13-21` |
| PB-GROUPS-02 | Global groups persist at `~/.pi/agent/pi-schematic/model-groups.json`. | `model-groups/store.ts:19` |
| PB-GROUPS-03 | Project groups persist at `<cwd>/.pi/pi-schematic/model-groups.json` (using Pi's project config directory name). | `model-groups/store.ts:19` |
| PB-GROUPS-04 | The persisted group document uses version `2` and a `groups` map. | `model-groups/store.ts:14`, `model-groups/types.ts:22` |
| PB-GROUPS-05 | Groups are addressed by names trimmed of leading/trailing whitespace; names empty after trimming are rejected. | `model-groups/store.ts:65-70` |
| PB-GROUPS-06 | Project groups are available only in a trusted project; otherwise group access is global-only. | `model-groups/command.ts:19`, `model-groups/store.ts:33` |
| PB-GROUPS-07 | A project group shadows a global group with the same name when resolving an effective role. | `model-groups/router.ts:73-82` |
| PB-GROUPS-08 | Group saves write a temporary JSON file and rename it into the selected scope's persistent path. | `model-groups/store.ts:198-215` |

## 2. Interactive `/model-groups` manager
| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-GROUPS-09 | `/model-groups` opens the interactive manager in TUI mode. | `model-groups/command.ts:6-27` |
| PB-GROUPS-10 | The manager cannot run in non-TUI mode; RPC calls receive a TUI-required notification. | `model-groups/command.ts:9-13` |
| PB-GROUPS-11 | Selecting `+ Add group` immediately creates an empty group, defaulting to project scope when trusted and global otherwise. | `model-groups/tui.ts:347-361` |
| PB-GROUPS-12 | The group editor allows moving a group between project and global locations. | `model-groups/tui.ts:226-239`, `model-groups/tui.ts:688-696` |
| PB-GROUPS-13 | Selecting the Name row activates an inline group-name input; committing renames the persisted group. | `model-groups/tui.ts:194-213`, `model-groups/tui.ts:366` |
| PB-GROUPS-14 | Adding a member walks through provider, model, and thinking selection. | `model-groups/tui.ts:435-454`, `model-groups/tui.ts:805-827` |
| PB-GROUPS-15 | The add-model picker offers only registry-available models with configured authentication. | `model-groups/tui.ts:263-265` |
| PB-GROUPS-16 | The add-model picker searches the complete selected provider's results using model ID, provider, provider/ID, and display name. | `model-groups/tui.ts:272-283` |
| PB-GROUPS-17 | The add-model picker displays ten model rows at a time, without limiting the underlying search results to ten. | `model-groups/tui.ts:625-636` |
| PB-GROUPS-18 | Each member can use `inherit` or a thinking level supported by its selected model. | `model-groups/tui.ts:291-295`, `model-groups/tui.ts:806-824` |
| PB-GROUPS-19 | The edit-model screen permits changing a member's thinking level or removing that member. | `model-groups/tui.ts:417-433`, `model-groups/tui.ts:774-786` |
| PB-GROUPS-20 | Deleting a group requires selecting `Delete group` rather than the default `Keep group`. | `model-groups/tui.ts:456-467`, `model-groups/tui.ts:834-841` |
| PB-GROUPS-21 | Deleting a same-named group in one scope leaves the other scope's group intact. | `model-groups/tui.ts:836-838`, `model-groups/store.ts:298-312` |
| PB-GROUPS-22 | Group rows identify their scope, member count, thinking selections, capability letters, and applicable validation warnings. | `model-groups/tui.ts:654-678` |

## 3. Capabilities and visibility
| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-GROUPS-23 | The production capability registry contains one constraint type, `modalities`. | `model-groups/constraints/registry.ts:19-21` |
| PB-GROUPS-24 | The supported modality vocabulary is `text`, `image`, and `reasoning`. | `model-groups/types.ts:4-5` |
| PB-GROUPS-25 | A model's `text` and `image` capabilities follow its registry input modalities. | `model-groups/constraints/modalities.ts:27-29` |
| PB-GROUPS-26 | A model advertises `reasoning` capability when its registry model has `reasoning: true`. | `model-groups/constraints/modalities.ts:27-29` |
| PB-GROUPS-27 | Without an override, a group's advertised capabilities are the union of its resolved members' modalities. | `model-groups/constraints/modalities.ts:35-39`, `model-groups/constraints/modalities.ts:43-52` |
| PB-GROUPS-28 | An explicit modality override may narrow the group but cannot add a modality that none of its members supports when creating/updating it. | `model-groups/store.ts:257-283`, `model-groups/constraints/modalities.ts:108-112` |
| PB-GROUPS-29 | The manager's optional-media toggle edits image capability; text is a required base when supported, while reasoning is not toggleable there. | `model-groups/tui.ts:310-320`, `model-groups/tui.ts:733-752` |
| PB-GROUPS-30 | Add-model and member rows show compact `T`/`I` capability chips; reasoning is intentionally omitted from these media chips. | `model-groups/tui.ts:625-630`, `model-groups/tui.ts:708-721`, `model-groups/modality.ts:46-61` |
| PB-GROUPS-31 | The agent's group guidance includes only effective group names and capabilities, not provider/model membership or thinking levels. | `index.ts:455-462` |
| PB-GROUPS-32 | In the interactive composer, a `#`-prefixed group mention autocompletes effective names and shows model/thinking details. | `model-groups/autocomplete.ts:13-25`, `model-groups/autocomplete.ts:69-96` |
| PB-GROUPS-33 | Boot validation marks refs missing from the registry or lacking configured authentication as unavailable and notifies the operator when its warning counts are nonzero. | `model-groups/store.ts:340-351`, `index.ts:946-949` |
| PB-GROUPS-34 | Corrupt or schema-invalid JSON loads as an empty configuration for that scope with a backup attempt and operator warning. | `model-groups/store.ts:104-139`, `index.ts:938-945` |

## 4. Spawn routing and requirements
| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-GROUPS-35 | `spawn` accepts an optional exact group name; omitting it inherits the parent's model and thinking. | `spawn/index.ts:303-322`, `model-groups/router.ts:201-212` |
| PB-GROUPS-36 | Unknown group names cause a visible fallback to the parent model/thinking rather than selecting a different group. | `model-groups/router.ts:201-212`, `spawn/renderer.ts:239-253` |
| PB-GROUPS-37 | A known group with zero members fails before a child session is created. | `model-groups/router.ts:211-216`, `spawn/index.ts:405-410` |
| PB-GROUPS-38 | A known group with no registry-resolved, authenticated usable member fails before a child session is created. | `model-groups/router.ts:120-127`, `model-groups/router.ts:211-216`, `spawn/index.ts:405-410` |
| PB-GROUPS-39 | A usable routed member is drawn uniformly by entry position on every spawn, so repeated calls can draw the same entry. | `model-groups/router.ts:129-135` |
| PB-GROUPS-40 | `spawn.constraints.modalities` requires an object shaped `{ required: ["text", ...] }`, not a bare array; unknown or invalid constraint keys/values are rejected. | `model-groups/constraints/modalities.ts:76-83`, `spawn/index.ts:363-377` |
| PB-GROUPS-41 | For declared capabilities, the router preferentially samples usable members satisfying the exact model requirement. | `model-groups/router.ts:129-135` |
| PB-GROUPS-42 | A declared capability must pass both the group's effective capability ceiling and the selected model's capability check; failure occurs before child creation. | `model-groups/router.ts:157-172`, `model-groups/router.ts:217-224`, `spawn/index.ts:405-410` |
| PB-GROUPS-43 | A routed member's thinking override wins over `spawn.thinking` or inherited thinking; the result is clamped to that model's supported levels. | `spawn/index.ts:404-416`, `model-groups/router.ts:138-147` |
| PB-GROUPS-44 | Routed spawn identity shows `group → provider/model • thinking`; unknown-group identity shows `group? fallback → provider/model • thinking`. | `spawn/renderer.ts:239-253` |

## Limits, edge cases, and failure modes

Selection is per call: there is no weighting, no-repeat exclusion, health-based routing, retry/failover, or optimizer (`model-groups/router.ts:129-135`, `spawn/index.ts:405-416`). An explicitly named group that lacks required capabilities must not be silently replaced by another role (`index.ts:459-462`). A stale non-empty override entirely outside the currently supported union falls back to the member union and is flagged as stale; an explicitly empty override leaves supported text as the base (`model-groups/constraints/modalities.ts:43-69`). Unsupported future config versions are not loaded or overwritten by the manager (`model-groups/store.ts:123-139`, `model-groups/store.ts:234-249`). The available model registry is used for selection, but a separately created child runtime can still reject the chosen model: routing does not provide an alternate model on that failure (`spawn/index.ts:488-494`).

## Known gaps / open questions (not baseline rows)

No confirmed unintended model-group behaviour identified from this baseline.
